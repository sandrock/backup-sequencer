Architecture and internals
================================

Developer-facing design of the sequencer. For usage see the
[help guides](../help/getting-started.md).

The spool and archiving handoff is specified in [the spool and archiving
model](archiving.md) (producer/consumer split, the `wip → stage → ready`
lifecycle) and is implemented. This file covers the engine's structure; see that
doc for the spool model in depth.


Components
----------------------------------------------------------------

- `src/sequencer.ps1` — thin entry point. Resolves config/state paths, loads the
  config, dispatches `plan` / `run` / `status` / `show` / `history`, and (on `run`) renders + sends
  the report.
- `src/lib/BackupCommon.psm1` — the engine. Pure-ish helpers plus the run loop.
- `src/recipes/*.ps1` — reusable step scripts parameterised by environment.
- `src/services/*.ps1` — bespoke per-service step scripts (same contract as a
  recipe; for services that don't fit a reusable pattern).


The step contract
----------------------------------------------------------------

A recipe or service script takes a single parameter, a `RecipeContext`, and uses it
to register its steps:

```
param($Recipe)
$Recipe.AddStep('dump', { param($ctx) ... })   # register a step
$Recipe.SetOverdue({ param($ctx) ... })        # kept, not called for now (coverage is the engine's)
$Recipe.SetValidate({ param($ctx) ... })       # optional: preflight prereq check
```

The engine loads the script once per service (which only *registers* steps), then
runs each step listed in the service's `steps`, in order, by invoking that step's
block with a shared context `$ctx`. A step throws on failure.

The context carries everything a step needs:

- `$ctx.Service` / `$ctx.RunId` / `$ctx.Now` — the service name, run id, reference time.
- `$ctx.OutDir` — where to write: the service's `wip/` dir for a backup step, its
  `stage/` dir for the archive step.
- `$ctx.Env` — the merged env, read via `$ctx.EnvValue(name, default)` /
  `$ctx.RequireEnv(name)`. Per-service parameters come from `env`, which is what lets
  one recipe serve many services and target different hosts.
- `$ctx.State` — a hashtable shared across this recipe's steps (e.g. `WasRunning`, so
  `start` only restarts what `stop` took down).
- `$ctx.EventsPath` / `$ctx.ReadEvents()` — read-only access to the event log, for
  archivers that route / prune / compute coverage from it.
- `$ctx.ConfiguredSteps` — the step names the service config lists, in run order
  (backup recipe only). Lets a step adapt to its siblings and a validate block check
  that steps meant to go together are configured together (e.g. `dump` leaves hot
  dirs out only when `hot-dump` is listed).

An archiver recipe returns its result (tier / path / snapshot, pruned paths) via
`$ctx.State['Result']`, which the engine records as `service.archived`.

A recipe (backup or archiver) may also register `SetValidate`, returning a list of
problem strings (empty = OK). The engine runs it — plus structural checks (recipe /
archiver scripts resolve, every configured step is registered, the archiver has an
`archive` step) — as a **preflight before any step runs**: a service that fails is
skipped (`service.end status=fail reason=invalid`) without being taken down, so a
doomed archive (missing password file, unreachable destination) never costs it its
downtime. The same checks back the `validate` command, which runs nothing. Validation
sits after the coverage/fit gates in a run, so it only vets services about to run;
`validate` vets every enabled service.

Env resolves along a scope chain, later overriding earlier: a backup recipe sees
`config.env ← service.env`; an archiver also sees `← syncArchive.env`.


Data model
----------------------------------------------------------------

Two files, single-writer each:

- `config.json` — admin-owned, declarative. Window, named resources, notify
  settings, a shared `env`, and a `services` map. Each service lists ordered
  `steps`; a step may set `retries` and `alwaysRun` (both honored), plus the
  `resources` it holds and a `timeoutSec` — the latter two are declared but not yet
  enforced (see Resource model).
- `events.jsonl` — engine-owned, append-only. One typed line per event
  (`run.begin`, `run.plan`, `service.begin`, `step.begin`, `step.end`,
  `service.end`, `service.skip`, `service.replaced`, `service.syncfail`,
  `service.archived`, `service.archive-pruned`, `service.archive-prunefail`,
  `trash.move`, `trash.delete`, `trash.hold`, `run.windowclosed`, `run.end`,
  `run.interrupted`, `run.acknowledged`, `notify.send`).
  Crash-safe and the single source of truth — e.g. archivers route and prune by
  `service.archived` / `service.archive-pruned` rather than by directory names.
  Anything the run output tells that a reader may need later is in an event:
  `run.begin` has `forced` (`none` / `window` / `all`), `service.begin` the
  estimate (`estSec`, -1 when unknown) and `mandatory`, `service.end` where the
  copy is (`kept`: `ready` / `dropped`). Every deletion is an event: `trash.move`
  {svc, reason, trashName}, `trash.delete` {trashName, bytes, files, durationSec,
  and svc/reason/fromRun from its move}, `service.archive-pruned` {path, bytes,
  files}, `service.archive-prunefail` {path, error}; a stale lock removed is
  `staleLockPid` on `run.begin`. When the archived copy is deleted follows
  `emptyTrash` (config root, per-service override): `service-end` and `run-end`
  delete it in the same run (a `trash.delete` whose `runId` equals its `fromRun`),
  `next-run` at the next run's start sweep, `manual` never: `trash.hold` {svc,
  trashName, reason, bytes, files} at the service's end, and the sweep skips the
  item, counted in `run.end` as `trashHeld` {items, bytes}. Only the
  `local-copy-dropped` item of a successful archive is deleted early; a copy whose
  archive failed is moved as `archive-failed` and waits for the sweep. The report mail is `notify.send` {status, error,
  to = recipient count}, after `run.end`. Events that close an action carry
  `status` and, when it failed, `error` (see [run-output.md](run-output.md)).
  Fields and types are only ever added; the log is never rewritten.

### Words

- A *service* is a configured backup target (a block under `services` in the
  config), not a systemd unit or a container. The bseq process doing the work
  is a *run*.
- `begin` / `end` describe a lifecycle: of a run (`run.begin`), of one service's
  backup in a run (`service.begin`), of a step (`step.begin`); on screen too.
- `start` / `stop` are reserved for really starting or stopping something
  (systemctl, docker compose): they appear only as step names chosen by a recipe,
  like the docker-compose recipe's `stop` and `start`.

### Time

- Event `ts` and run ids are written in UTC (`...Z`, `20261118-131904-...`).
  Logs written before this have local time with its offset; both read the same.
- Events are read with `ConvertFrom-EventLine` (`[EventLog]::ParseLine`), which parses `ts` from the raw
  string to an exact UTC date. Plain `ConvertFrom-Json` turns it into a local
  date and drops the offset, and differences then come out an hour wrong across
  a DST change.
- Durations and ages are computed in UTC. Calendar decisions stay local on
  purpose: the window, the gfsy periods (day, ISO week, year). Displays (run output,
  `show`, `history`, `status`, `plan`) convert to the viewer's zone (`TZ` or the system's).

"Current state" is a projection folded from the event log
(`Get-ServiceProjection`): per service, last success, the last finished run's step
durations (a run still in progress does not change them, so an estimate never
collapses to a partial run),
last size in bytes, consecutive failures. Planning, the pre-flight space check,
and reports all read this projection — nothing else is persisted.


Run lifecycle
----------------------------------------------------------------

1. Take the single-instance lock (a second run exits immediately).
2. Emit `run.begin`; empty `trash/` (off the publish path, each item logged);
   fold the projection;
   compute the plan; emit `run.plan`.
3. For each planned service, while inside the window (unless `-ForceWindow`) and it
   fits the time left (unless mandatory or `-ForceAllJobs`; see [scheduling.md](scheduling.md)):
   - emit `service.begin`; pre-flight free-space check: last recorded size x
     `headroomRatio` + `headroomGiB` (config `spool`, top level and per service);
   - build the service's env (the scope chain), load the recipe (registering its
     steps), then run each listed step via `Invoke-BackupStep` (timing, retries,
     events), producing the artifact set into `wip/<service>/`;
   - after a failure, skip normal steps but still run `alwaysRun` steps (e.g.
     `start`) so the service is never left down, then move the partial to `trash/`;
   - on success, promote `wip → stage`, run the optional sync-archive step, then
     publish `stage → ready` (replacing + notifying if the previous was unconsumed);
   - record the produced size, emit `service.end`.
4. Emit `run.end`; release the lock. The entry point then renders the report and
   sends it if notifications are enabled.

### Interruption (safe abort)

bseq is a backup tool, not a service manager. It stops and starts a service only as
steps its own recipe declared, to take a consistent backup; it knows nothing of what
a service is (a container set, a VM, a systemd unit, nothing). So when a run cannot
finish normally it does not try to reconcile state — that would assume a recipe's
`start` is both present and safe, which it is not during a shutdown or for a recipe
that manages no services.

On `SIGTERM` (`systemctl stop`, shutdown), `SIGINT` (Ctrl-C) or `SIGHUP` (a lost
terminal), a handler asks the run loop to stop. The loop finishes the current step,
then aborts at the step boundary: it emits `run.interrupted` {svc, step, reason}
naming the service left mid-backup, writes no `run.end`, runs no recovery step, and
releases the lock. The service is left as it is; the admin brings it back up (recovery
is the admin's, so a reboot or a stop never silently restarts production services; a
`bseq step start` helper to do this is planned but not yet implemented). A hard
kill or power loss records nothing — there the
interrupt is inferred from a `run.begin` with no `run.end` and no live lock holder,
and the mid-backup service shows as "died in <step>". Either way the run shows
`interrupted` in `status`/`history`, and the next run's report lists it until it is
acknowledged (`bseq ack`) or a later clean backup supersedes it.

This behaviour is fixed as `abort`; the `onInterrupt` config key reserves the name
for a future opt-in `recover` mode (best-effort restart on a plain stop, never on a
shutdown), which is not implemented.


Planning
----------------------------------------------------------------

`Get-BackupPlan` is a pure function of `(config, projection, overdue-by-service,
time)`. It scores every enabled service — `overdue` (age / target interval, or the
archiver's own coverage) plus a small size nudge — and returns them most-overdue
first, with mandatory services forced to the front. The run loop then packs the
window: it skips a service already covered for its period, runs what fits the time
left, and guarantees at least one job per window so progress is never zero. Being
pure, `plan` has no side effects and the scoring is unit-testable. See
[scheduling.md](scheduling.md) for the score and the window-packing rules.


Resource model
----------------------------------------------------------------

Each step lists named resources (e.g. `diskA`, `net-out`), each a lock with a
capacity (default 1). Steps sharing a resource cannot overlap; steps on disjoint
resources can. The current executor runs strictly sequentially; the declarations
exist so a parallel executor can be added without touching any config. In the same
way, a step's `timeoutSec` is recorded but not enforced — hard per-step timeouts
are a later iteration.


Adding a recipe or a service
----------------------------------------------------------------

- Recipe: add `src/recipes/<name>.ps1` taking `param($Recipe)`; register its steps
  with `$Recipe.AddStep` and read parameters from `$ctx` (the env scope chain).
  Point a service's `script` at it and supply the variables in the service's `env`.
- Bespoke: add `src/services/<name>.ps1` with the same contract when no reusable
  pattern fits. Oddballs are first-class — they just skip the shared recipe.

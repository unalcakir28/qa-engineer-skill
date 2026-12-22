# Phase 2 in full — running the list

Read this before the first case executes, every run — whether you execute the
list yourself or brief executors. `SKILL.md` keeps Phase 2 as a checklist of
one-line steps; this file is the full text of each rule.

You are no longer designing, you are executing. Walk the case list in ID order
and let the file be the single source of truth — that's what keeps you from
working blind or losing your place halfway.

- **Re-read the target's revision at every phase boundary**: before execution,
  before verification and before the report. A shared environment can be
  redeployed under a running test. When the revision changed, record the time
  and both revisions. Re-run every candidate finding on the new revision. A
  candidate the redeploy fixed is refuted, not reported.
- **Check which process serves the target before trusting it** — at the start of
  the run and before every re-run after a rebuild: who owns the port, and since
  when. A stale instance left over from an earlier run serves old code without
  any sign of it, and a rebuild does not always replace the running process.
  **Then check who else consumes the same data store and queues.** On a shared
  environment another instance (another session's build, an old checkout) can
  connect to the same database and broker and take jobs off the same queues. The
  target then looks healthy while part of its asynchronous work runs code that is
  not under test. Before trusting an asynchronous result, list every process
  connected to the same store or broker. With a foreign consumer present, verify
  at a level that does not go through the queue, and leave that process alone:
  it is not yours to stop.
- **Start and stop only your own processes.** A start helper refuses a port that
  is already bound instead of sharing or freeing it, and records the PID it
  started. Teardown kills only a recorded PID, never "whatever listens on :N":
  that can be another lane's instance or the user's own.
- **Never pass a secret's value to a command whose output is captured** (e.g.
  `grep -c "$TOKEN" file`): the value can end up in the log or the evidence.
  Test for its presence by name or by hash.
- **Update the file as you go**, case by case: status + evidence on each row, not
  a batch write at the end. If the run is interrupted, the file shows exactly
  where it stopped and what's left.
- **Track progress out loud** in a task list — one task per category group, or per
  tier — so the user can see 32/47 rather than a silent ten-minute gap.
- **Discovered a scenario mid-run?** Append it to the list with a new ID and mark
  it as discovered (`KPN-048*`), then run it. Never execute a case that isn't in
  the list, and never let the list drift out of sync with what you actually did.
- Prefer real execution over reasoning about code. A status is only `PASS` if you
  observed the actual result.
- **Exploratory / manual first**, against the running system: HTTP client for
  APIs, the CLI, the browser for UI. Watch the response body *and* the status
  code, the DB, and the logs — bugs hide in the log line nobody read.
- **Then automated tests** for what's worth keeping: turn the sharpest cases
  (especially every reproduced bug) into unit/integration/e2e tests in the
  project's existing framework and conventions. Run them; paste real output.
- **Then the machines that test better than you can by hand.** Some checks are
  cheap to run and cover input space no hand-written case list reaches — spec
  fuzzing, property-based tests, a load smoke, fault injection, a mutation-score
  check on the changed module. `references/automation-toolbox.md` says which one
  fits which situation and what it costs; at L3 pick at least the ones that match
  the surface you're testing, and report what they found (or that they found
  nothing, which is also a result).
- **Close execution with a data-integrity sweep**: the invariant queries in
  `references/automation-toolbox.md` (orphan rows, null tenant ids, negative
  balances, broken totals) over whatever the run touched. Cheap, and it catches
  the corruption that no single case looks for.
- **Fixture isolation is a precondition, not a courtesy.** Any case that mutates
  state (activates/deactivates a record, spends a budget, extends a date, changes
  a status) either creates its own fixture or restores what it changed —
  otherwise it poisons every case that runs after it, and you spend the rest of
  the run chasing FAILs that are really *its* footprints. When re-running after
  earlier scenarios touched shared data, re-seed instead of trusting leftover
  state. Patterns — prefix schemes, per-agent isolation, cleanup strategies,
  synthetic-value validity: `references/test-data.md`.
- **Check who you are before every write.** When a case writes through a
  session, a browser or a credential that the tooling can rename, reconnect or
  reassign, read the signed-in identity right before each write and compare it
  with the identity the case expects. Checking once at the start of the session
  is not enough: a reconnect can hand the same handle to another account, and
  the write lands there. Executors never select or switch the lane's session
  themselves.
- **Know the way back before a destructive write.** Before a case overwrites or
  deletes something on a shared or human-owned fixture, take a snapshot of the
  original and confirm it can be retrieved. If it cannot, the case uses a
  throwaway fixture or stays `NOT RUN` with the reason. A later or deferred pass
  inherits every "not restorable" skip of the earlier pass and never re-opens it
  on its own.
- **On an unexpected cluster of FAILs, suspect your own harness first.** Several
  cases failing at once with the same shape usually means the test setup is
  wrong, not the code: a synthetic value that fails validation, a stale token, a
  wrong base URL. Before reporting anything, log the full response body and
  separate *validation* rejections from *business* rejections (same status code,
  different error body). State your suspicion, prove it, then either fix the
  harness and re-run or report the real bug. A validation 400 mistaken for a
  business 400 produces a confidently wrong finding.
- **Observe UI state, never reset it by removing what the framework owns.** A
  harness that "clears" leftover toasts, dialogs or rows by deleting their nodes
  pulls DOM out from under the UI framework, which can crash or blank the app on
  its next update — a crash that is the harness's, not the product's. Mark what
  already exists and count only what is new, or close it through the app's own
  controls.
- **Compare values as values in an oracle, never as reformatted strings.** When
  a harness checks what the system returned against the source of truth, parse
  both sides into a type that holds the value exactly (an arbitrary-precision
  decimal for amounts, a parsed instant for timestamps, a key-sorted structure
  for objects) and compare those. Normalising text instead (stripping trailing
  zeros, reformatting a date, serialising objects in insertion order) breaks on
  the first input the normaliser did not foresee and produces FAILs that are the
  harness's own.
- **Make a negative assertion on parsed values, never on serialised text.** A
  check that X must not appear compares parsed fields, ids and amounts. A
  substring search over a serialised body (`!body.includes('33')`) matches
  unrelated ids and numbers and produces FAILs that are the harness's own.
- **Follow the smell.** When something looks off, stop marching through the
  list and dig: shrink the case to the minimal reproduction, vary one input at
  a time, find the boundary where behaviour flips. Then append the new cases you
  just discovered to the list.
- Test what the system *allows*, not just what the UI offers: call the endpoint
  directly with values the form would have blocked, skip a step in the wizard,
  hit the URL of a page you shouldn't reach yet.
- **Archive the raw evidence.** The report quotes evidence; the archive *keeps*
  it. Save the full raw exchange (request + response, or command + output) for
  every FAIL, every reproduced finding, and the sampled PASSes into
  `.qa/evidence/<YYYY-MM-DD>-<feature>/`, one file per case ID, and link them
  from the case rows. Weeks later, when a finding is challenged, the raw data
  answers instead of memory. Two hard rules: evidence files can contain tokens
  and PII, so `.qa/evidence/` is **never committed** — add it to `.gitignore`
  the first time you create it — and archives older than the last few runs are
  pruned only with the user's consent.
- **Never fabricate a result.** No invented output, no "this should return 400".
  If you couldn't run it, the verdict is `NOT RUN`.
- Blocked by the environment? Say so in one line, mark those cases `BLOCKED`, and
  keep going with what you *can* run. Ask the user rather than guessing how their
  setup works.

## Parallelising a large list

A 60-case list executed in one context degrades near the end — attention drifts
to wrapping up. At **L3**, and on any L2 run that grew past ~40 cases, split
execution by category group across Sonnet subagents. The group split, the
fixture-isolation rule, lanes for resources that exist only once (a session a
human signed into, a single device), the rules that keep a parallel run honest (raw
evidence per case; a subagent's PASS is a claim, sample-verify it) and when the
lead may execute a scripted list itself instead are in `references/run-modes.md`
— read it before delegating.

You merge the results, run Phase 3 verification yourself, and keep ownership of
the verdict. You are the one signing the report.

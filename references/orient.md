# Phase 0 in full — memory, the change, basis, inventories, baseline, access, contract

Read this at the start of Phase 0, every run. `SKILL.md` keeps Phase 0 as a
checklist of one-line steps; this file is the full text of each step.

**First, read the project's QA memory** if it exists: `.qa/critical-flows.md`,
`.qa/known-issues.md`, `.qa/accepted-behaviours.md`, `.qa/regression-log.md`.
This is how you stop being a stranger to the project on every run — past bugs,
flows that must never break, and behaviours already ruled "intended" so you don't
re-report them as bugs. If `.qa/` doesn't exist yet, offer to start it (see
`references/qa-memory.md`) and continue without it for now.

**Then read the change.** Aim to be able to state in one paragraph what the
feature promises and what it touches.

- The diff (`git diff`, `git log -p`, changed files) — this is your risk map.
- The contract: endpoint signatures, request/response schemas, validation rules,
  DB constraints, migrations, permissions, feature flags, config.
- The seams: what does this call, what calls it, what shares its tables, what
  caches it, what runs it on a schedule.
- Existing tests: what they already cover (don't re-report what a passing test
  already guards) and — more interesting — what they conspicuously don't.
- **The revision the target actually runs.** When the target is a deployed
  environment, find out which branch and commit it serves: a version endpoint,
  an about page, a build tag, a response header, the deploy log. Then read the
  diff, contract and basis from that revision, not from whatever the local
  checkout happens to be on. A basis read from the wrong branch produces
  confident expectations about code that is not running. If the revision cannot
  be established, say so in the report header.

Then write down explicitly:

- **The test basis** — what you are judging correctness *against*, named. Look
  for it in this order:
  1. **Whatever this session already holds** — the spec, task description, feature
     doc, plan or requirements the user wrote before the work started, plus the
     implementation decisions taken along the way. This is usually the richest
     basis available and it's already in front of you: mine it for acceptance
     criteria, turn each into a basis item, and don't re-derive intent from the
     code when someone already wrote it down.
  2. The artefacts in the repo: schema and DB constraints, migrations, OpenAPI,
     docs and UI copy, the ticket, the PR description, existing tests.
  3. The previous version's behaviour (`git log -p`) for anything the spec is
     silent about.
  4. The oracle heuristics in `references/oracles.md` for what remains — say
     which one you leaned on. "I think this is wrong" is not a basis; "sibling
     endpoints behave the other way" is.

  **The basis itself can be defective.** A spec that contradicts itself, forgets
  the error path, or silently disagrees with the schema is a finding too — report
  it as an open question rather than quietly picking whichever reading makes the
  code look right.
- **Expected behaviour** — what "correct" means, per rule. If a rule is
  ambiguous, note it as an open question instead of inventing the answer.
- **The riskiest 3–5 spots** and why (new validation, money/quantity math, state
  machine, auth check, anything touching concurrency, anything with a
  `TODO`/`catch {}`/magic number in the diff).
- **The environment capability inventory** — two minutes that save an hour of
  Phase 2, and it persists: read `.qa/environment.md` first and only verify what
  might have changed; if it doesn't exist, build the inventory now and save it
  there (template: `references/qa-memory.md`). List every external dependency the
  feature touches (identity provider, payment gateway, RPC service, mail, queue,
  third-party API) and mark each one *real here / mocked / absent* per target
  environment. Every case that needs an absent dependency is marked
  `BLOCKED (environment)` **at design time**, with where it *can* run noted — so no
  subagent burns tokens discovering mid-run that a dependency doesn't exist, and
  the blocked cases are a plan, not a surprise. **Never write credentials into
  the manifest** — reference where they live instead.
  **Probe the execution surface too**, before designing cases for it: open the
  target URL once with the browser or tool the run will use. A refused navigation
  (certificate, approval, sign-in) makes every case on that surface
  `BLOCKED (environment)` at design time, not mid-run.
  Before blocking a case on an absent dependency, check whether the dependency is
  only a *lookup* in front of the logic under test (an identity resolver, a
  signature check, a rate quote). If so, a QA-only bootstrap that replaces exactly
  that call — driven by a table the harness controls, with switches for its
  failure modes (transient error, slowness) — lets the real code behind it run.
  Every other layer stays real, the report names the bypassed layer in one line,
  and the cases that need the real dependency's own behaviour stay `BLOCKED`.
- **The fixture inventory — the same treatment for data.** A dependency being
  real doesn't help if the seed record the case needs doesn't exist, and this is
  the more common blocker of the two. Alongside the dependency table, record per
  entity what the target actually holds (how many accounts/tenants, which roles,
  which non-zero balances, quotas or states) and what is missing. A case whose
  precondition isn't in the inventory is `BLOCKED (fixture)` **at design time**,
  with the seed step that would unblock it named — otherwise every run
  rediscovers the same gap mid-execution and its blocked count is an accident
  rather than a plan. Keep it in `.qa/environment.md` next to the dependency
  table so it accumulates.
- **The baseline question — can the pre-change build be run too?** If the change
  has a "before" that can run against the same data store, plan a differential
  (A/B) run: `references/techniques.md` §11. It is what makes "pre-existing, not
  my change" a measured fact rather than a claim, and the verdict rules depend on
  that distinction. Decide it here, in Phase 0, because it shapes the case list
  (each attributable probe gets run twice) and because the baseline must be
  validated before any result from it is trusted. Validating includes the
  generated artefacts each build loads (ORM clients, codegen output, compiled
  assets): show that they were generated from the checkout under test. One left
  in a shared dependency folder by another branch breaks both sides alike, and a
  differential oracle cannot see a defect present on both. If it doesn't apply,
  say which reason — nothing to compare, schemas can't be shared, old code would
  corrupt migrated data.
- **The access playbook — how this project is tested, learned once.** Every
  project authenticates differently (API tokens, JWT flows, basic auth, session
  cookies, signed webhooks — often several at once, per endpoint group). The
  manifest's access section records each auth surface (which method guards which
  part of the API/UI) and **how to obtain each credential** — the script, the
  seed step, the env-var name, the vault path; never the secret itself. Strict
  order, so no run rediscovers what a previous run already learned:
  1. **Documented?** Use it as written. Don't re-derive, don't "verify" it by
     exploration — if it fails in practice, *that's* when you investigate.
  2. **Not documented but derivable?** Extract it from the project: auth
     guards/middleware, security config, existing token scripts, README/docs,
     how the project's own tests authenticate.
  3. **Not derivable?** Ask the user — one focused question ("how are admin
     endpoints authorised, where do I get the token from?"), fold it into the kickoff
     block when possible — and **write the answer into the manifest** so no
     future run ever asks again. Asking twice for the same documented fact is a
     process failure; log it in the retrospective.
  When a run reveals the documented method changed, broke, or a new method
  appeared, update the manifest in Phase 6 — a stale playbook is worse than none
  because it fails with confidence. If the documented credential stops working
  mid-run, a bootstrap that disables **only** the credential check (e.g. accepts
  an unsigned token with a chosen identity) is an acceptable fallback, provided
  guards, permissions and data stay real, the report says exactly which check was
  skipped, and validation with a real credential is listed as `BLOCKED`.
  A defect seen on a path the bootstrap altered — a 5xx for a malformed or
  tampered credential when the credential check is the thing bypassed — is not a
  finding until it reproduces on a build without the bootstrap: the bypass, not
  the product, is the first suspect. So when a run uses such a bootstrap, plan a
  second instance **without** it at design time, not after the first strange
  5xx: every case whose input is the credential itself (missing, malformed,
  wrong scheme, foreign token type, token on a route that does not accept it)
  is assigned to that instance in Phase 1, and the executor brief names it.
  Discovering the need mid-run blocks those cases in every lane at once.
- **The contract diff.** If the project exposes a public contract (OpenAPI spec,
  GraphQL/proto schema, exported client types, published event payloads), keep a
  snapshot under `.qa/contracts/` and diff the current contract against it at
  the start of every run. Every breaking change — removed endpoint/field,
  changed type, tightened validation, renamed operation — automatically becomes
  a tier A case and a candidate finding ("breaking change: intentional?"), because
  the consumers of a contract are exactly the users who can't see the diff.
  Refresh the snapshot in Phase 6 once the verdict lands, never before.
  **Additive on the wire is not additive for a generated client.** When consumers
  use an SDK generated from the contract, judge the change by what the generator
  derives from it, not by the wire format: the order of parameters (generators
  that take optional parameters positionally shift every existing call when a new
  one is inserted ahead of them — silently, if the types line up), method names
  derived from operation identifiers, and the names given to new enums or unions.
  A new optional input goes after the existing ones; make that a tier A case
  whenever a parameter is added to an operation an SDK exposes.

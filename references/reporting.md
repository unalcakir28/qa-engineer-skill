# Reporting: severity rubric, template, quality bar

## Severity rubric

| Severity | Meaning | Examples |
|---|---|---|
| **S1 – Critical** | Data loss/corruption, security or tenancy breach, money wrong, feature unusable for everyone, no workaround | Another tenant's records readable; payment charged twice; stock goes negative; totals wrong; auth bypass; unrecoverable state |
| **S2 – High** | Core scenario broken or silently wrong for a real subset of users; ugly workaround only | Validation missing so bad data persists; illegal state transition accepted; list leaks soft-deleted rows; race creates duplicates; 500 on a normal flow |
| **S3 – Medium** | Edge case wrong, poor error handling, misleading message, wrong-but-recoverable behaviour | Unhelpful/raw error text; boundary off-by-one on a rare limit; pagination duplicates a row; timezone shifts a display date |
| **S4 – Low** | Cosmetic, wording, minor UX, inconsistency with no functional impact | Label truncation; inconsistent date format; missing loading indicator |
| **Risk** | Not reproduced (yet) but code/behaviour suggests a real problem | Unbounded query with no index; `catch {}` swallowing errors; missing idempotency key |
| **Question** | Requirement is ambiguous — behaviour may be intended | "Should an expired coupon on a pending order stay valid?" |

Silent-and-wrong beats loud-and-broken in severity: a wrong number nobody
notices is worse than an error page.

## Report template

Use this structure. Keep it scannable — the worst finding goes at the top.

```markdown
# Test Report — <feature> — <date>

## VERDICT: <GO | GO WITH RISK | NO-GO>
> Rationale: <the rule that produced it, e.g. "1 open S1 (#3)">
> <If NO-GO: what must be fixed before this can ship.>

## Summary
- Level: <L1 smoke | L2 standard | L3 release gate | focused> — <user-selected / default>
- Scope: <branch/commit, environment, tier plan (A: … / B: … / C: … / D: …)>
- Result: <N> scenarios run — <N> PASS / <N> FAIL / <N> BLOCKED / <N> NOT RUN
- Findings: <N>×S1, <N>×S2, <N>×S3, <N>×S4, <N> risk, <N> open question(s)
- Most critical finding: <one sentence>

## Findings (by severity)

### [S1] <short title>  ·  `KPN-021`
- **Where:** <endpoint / screen / file:line>
- **Reproduction:**
  1. <exact step, with the exact request/input>
  2. ...
- **Expected:** <...> — *basis:* <requirement / schema / constraint / doc>
- **Actual:** <...>
- **Evidence:** <real response body / log line / DB row / screenshot path>
- **Verification:** reproduced <N> times from a clean state; alternative
  explanations ruled out: <stale build / bad test data / malformed request / intended behaviour>
- **Likely cause:** <file:line + one-line diagnosis, if known>
- **Impact:** <who is affected and how badly>
- **New:** <introduced by this change | pre-existing>

### [S2] ...

## Risks and observations
- <not reproduced, but worth attention — with reasoning>

## Open questions
- <ambiguous requirement — needs a product decision>

## Coverage summary (by category)

Every row of the catalogue must appear here; a zero row needs its reason stated.

| # | Category | Scenario | PASS | FAIL | NOT RUN | Note / rationale |
|---|----------|---------|------|------|---------|----------------|
| 1 | Happy path | 5 | 5 | 0 | 0 | |
| 2 | Functional mechanics | 8 | 7 | 1 | 0 | |
| 3 | Negative / validation | 11 | 9 | 2 | 0 | |
| 4 | Boundary value | 9 | 8 | 1 | 0 | |
| 5 | Equivalence class | ... | | | | |
| 6 | Combination (decision table / pairwise) | ... | | | | |
| 7 | Permission / tenancy | ... | | | | |
| 8 | State & sequence | ... | | | | |
| 9 | Concurrency & idempotency | ... | | | | |
| 10 | Data integrity | ... | | | | |
| 11 | Edge data | ... | | | | |
| 12 | Error handling & resilience | ... | | | | |
| 13 | Security | ... | | | | |
| 14 | Regression & integration | ... | | | | |
| 15 | Exploratory / bug hunting | ... | | | | |
| 16 | Performance | 0 | | | | dev DB has a single record — no meaningful measurement |
| 17 | Compatibility / responsive / a11y | ... | | | | |
| 18 | Localisation & formats | ... | | | | |
| 19 | Config / migration / deploy | ... | | | | |
| 20 | Observability | ... | | | | |

## Case list

Full list in the file: `.qa/suites/<feature>.md` (or `test-cases-...md`).
In the report, either link to the file or copy the table here.

| ID | Tier | Category | Scenario | Expected | Actual | Status |
|----|------|----------|---------|----------|-------------|-------|
| KPN-001 | A | Happy | ... | ... | ... | PASS |
| KPN-014 | A | Boundary | ... | ... | ... | FAIL (S2) |
| KPN-041 | C | Critical flow smoke | ... | ... | ... | PASS |

## Excluded from scope
- <categories skipped due to level — which ones, why>
- <deliberately deprioritised — be honest>

## Automated tests added
- `path/to/test_file.py::test_name` — <what it guards> (was failing before fix X)

## Pre-production checklist
| Area | Status | Note |
|------|-------|-----|
| Migration & data (reversible? indexes?) | OK / RISK / N/A | |
| Backward compatibility (old clients, queue messages) | | |
| Config & feature flag (including the off path) | | |
| Security & privacy (auth, secrets/PII in logs, rate limit) | | |
| Operability (logging, metrics, rollback plan) | | |
| Housekeeping (test data, tests added to CI) | | |

## What a human still needs to check
- <real payment / e-mail deliverability / visual UX / real load / an account I can't reach>

## Suggested fix order
1. [S1] <finding> — <one-line fix idea>
2. [S2] ...

> In report-only mode the report ends here: "Would you like me to make these fixes?"

## Fixes made *(only if a fix was requested)*
| # | Finding | Fix | File | Verification |
|---|-------|----------|-------|-----------|
```

## Quality bar for a finding

A finding is only useful if someone else can act on it. Before writing one down:

- **Verified:** it survived the Phase 3 refutation pass — reproduced from a clean
  state, alternative explanations ruled out, checked against
  `.qa/accepted-behaviours.md`. An unverified item is a Risk, not a bug. When
  there is no human tester downstream, a false alarm is more expensive than a
  missed S4: it trains the reader to skim.
- **Reproducible:** exact input, exact steps, minimal case. "Sometimes fails" is
  not a bug report — find the trigger, or file it as a Risk and say what you saw.
- **Evidence, not adjectives:** paste the actual response, log line or DB row.
  Never invent output you didn't observe.
- **One bug per entry:** don't bundle three problems into one item; don't split
  one root cause into eight items (group them and name the root cause once).
- **Expected clearly justified:** cite the requirement, doc, schema constraint
  or convention that makes the actual behaviour wrong. If nothing justifies it,
  it belongs in Open questions, not Findings.
- **No blame, no drama:** describe behaviour, not the developer.

## Honesty rules

- Verdicts reflect what you actually ran. `NOT RUN` is respectable; a fake
  `PASS` destroys the value of the whole report.
- If the environment blocked you, say which cases were blocked and why.
- If you found nothing, the report is still the deliverable: the case list with
  its statuses shows what was attacked, which is what makes "no bugs found"
  believable.
- State the depth you chose and what you skipped. Untested-and-declared is fine;
  untested-and-implied-tested is a lie the user will discover in production.

## Phase 3 in full — verify every finding before you report it

Read this in Phase 3, every run that has a candidate finding.

A false alarm costs the user more than a missed minor bug: it teaches them to
skim your reports. So each candidate finding gets an adversarial second pass —
at L1 for S1/S2 findings, at L2 and L3 for all of them. Try to **refute** it:

- Re-run it clean, from a fresh state, and confirm it reproduces. Once is an
  anecdote.
- Ask what else could explain it: stale build, a redeploy since the case ran, bad test data, my own wrong
  request, a misread requirement, an env-only quirk, a harness bypass on the
  path (a QA bootstrap that disables a check), a pre-existing bug unrelated
  to this change (still a finding — but labelled as pre-existing).
- **"Pre-existing" is a measurement, not a hunch.** That label decides whether
  the finding blocks the release (`references/release-gate.md`), so it needs the
  same evidence standard as the finding itself. With a baseline available, re-run
  the probe against it and attach both outputs; without one, reading the diff and
  the blame history is the fallback — and then the label is written as
  *likely pre-existing*, not as fact.
- Check `.qa/accepted-behaviours.md`: is this intended behaviour someone already
  decided on?
- Confirm "expected" is anchored in something real — a requirement, schema,
  constraint, doc or convention. If nothing anchors it, it's an **open question**,
  not a bug.
- **A timing finding needs its benign orderings filtered out before it is a
  number.** A run that interleaves events will also produce interleavings where
  the outcome is simply correct — the state changed after the work finished, the
  second actor arrived once the first had committed, the setting was applied after
  everything it governs had already run. Counting those in makes the defect look
  several times larger than it is and the whole finding collapses the moment
  someone checks. So define, in the harness, what makes a round *genuinely* wrong
  (some actor demonstrably observed the new state and the invariant still broke),
  classify each round against it, and report the classified count with the benign
  ones shown separately. One such finding first measured 13 bad rounds out of 25;
  once the rounds where the change had simply arrived last were separated out, the
  real number was 3 out of 30 — same defect, one tenth the claim.
- Reduce to the minimal reproduction and capture the exact evidence.
- **An artefact you eliminate is fixed where it lives, in the same run.** When a
  FAIL turns out to be the harness — a script comparing the wrong things, a broken
  query, a snapshot that includes a column some unrelated guard touches — correct
  the script, or if that is not possible annotate the case row with the artefact
  and the manual check that replaces it. Otherwise every later re-run of the same
  script re-surfaces the same FAIL and someone diagnoses it again from scratch;
  one follow-up run re-diagnosed two artefacts that the previous run had already
  eliminated, because only the report remembered them.

Anything that survives becomes a finding with `verified: yes`. Anything that
doesn't either drops or moves to Risks with the reasoning shown. Never inflate
severity to make a report look productive.

## Phase 4 in full — report and give a verdict

Read this at the start of Phase 4, every run.

Write the report to a file — with QA memory: `.qa/reports/YYYY-MM-DD-<feature>.md`
(never at the `.qa/` root); without: `test-report-<feature>-<date>.md` — and
deliver it. Structure, severity rubric and templates:
`references/reporting.md`.

- Every finding: severity, one-line summary, exact repro steps, expected vs
  actual, evidence (real response/log/DB row), and probable origin (`file:line`).
- Separate **bugs** from **risks/observations** (real concern, no reproduction)
  and from **open questions** (ambiguous requirement — don't guess).
- Order by severity; lead the summary with the worst thing you found.
- State the level you ran (and who chose it), the tier plan, the coverage summary
  table, the case list with final statuses (or a link to its file), and the
  techniques you applied — so the depth is auditable, not asserted.
- **End with a release verdict: `GO` / `GO WITH RISK` / `NO-GO`**, the rule that
  produced it, and the pre-production checklist. Both live in
  `references/release-gate.md` — read it before writing the verdict.
- **`BLOCKED` is a debt, not a footnote.** Every `BLOCKED` case goes into an
  explicit "to run in another environment" list in the report — case ID, what blocks
  it, and the environment where it *can* run. Carry the same list into
  `.qa/regression-log.md` in Phase 6 as an input for the next run; a blocked case
  that is never re-queued is a coverage hole wearing an honest label.
- Add a short **"what a human still needs to check"** section: real payment
  rails, e-mail deliverability, third-party sandbox gaps, visual/UX judgement,
  real-load behaviour. Knowing your own blind spots is part of being trustworthy.
- If you truly found nothing, say what you tried — the case list with statuses *is*
  the answer, and far stronger than "looks good to me".
- **In the default (report-only) mode this is where you stop.** Close with a
  severity-ordered list of what you'd fix and one question: shall I fix these?

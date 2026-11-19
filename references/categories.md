# The category catalogue

Read this in Phase 1, every run, before writing the case list. `SKILL.md`
states the rules for walking it (level ranges, **always** vs **if applicable**,
"skipped due to level"); this file holds the rows and the rules that close
the walk.

## The catalogue

| # | Category | Generate cases for | When |
|---|----------|--------------------|------|
| 1 | **Happy path** | The main flow end to end, plus every meaningful variant of it (each payment method, each user type, each entry point) | always |
| 2 | **Functional mechanics** | Every button, link, form, filter, sort, redirect, tab, modal, breadcrumb, back/cancel, empty-state CTA: does it do what its label promises and land where it should? Every CRUD verb on every resource, including list/export/bulk | always |
| 3 | **Negative / validation** | Missing, empty, whitespace-only, wrong type, wrong format (e-mail, phone, IBAN, date), wrong enum, malformed JSON, unknown extra fields, wrong password/expired code combinations | always |
| 4 | **Boundary values** | min-1 / min / min+1 / max-1 / max / max+1 on every bound: string lengths (incl. the DB column width), quantities, prices, dates, page size, list count, file size, quota, rate limit | always |
| 5 | **Equivalence classes** | One representative per valid class and per *invalid* class of each input, so the case count stays sane while coverage stays real | always |
| 6 | **Combinations** | Decision table for multi-condition rules, then pairwise across factors (role × state × method × locale) instead of the impossible full cross-product | always |
| 7 | **Permissions / tenancy** | Every role × every action, anonymous, expired/tampered token or API key, revoked key, missing scope, IDOR (user A fetches B's id), other tenant's data in lists/search/export/counts, privilege escalation, per-key rate limit and quota, key leaked into logs or error bodies | always (if auth exists) |
| 8 | **State & sequence** | Every legal transition, and every *illegal* one: cancel a cancelled order, pay twice, approve then edit, act on an expired record, use a one-time token twice, A→B→A, back button then resubmit | always (if state exists) |
| 9 | **Concurrency & idempotency** | Double submit, two tabs, retry after timeout, two writers on one row, 20 parallel requests against one stock/balance/counter, duplicate webhook, overlapping scheduled job. **Run at least one of these against the real dependency** — a suite of doubles cannot observe a lock, an isolation level or a commit order (non-negotiable #9) | always |
| 10 | **Data integrity** | After each mutation read the source of truth (the DB row, not the response echo): no orphans, totals reconcile, soft-deletes invisible everywhere, timestamps/audit set, full rollback on partial failure, side effects exactly once | always |
| 11 | **Edge data** | Turkish characters (`İ ı Ş ş Ğ ğ Ç ç Ö ö Ü ü` and the `i/İ` uppercase trap), emoji, RTL, 10 000-char strings, `0`, `-1`, `0.001`, int/float limits, money rounding, leap day, DST, timezone-crossing dates, `null` vs missing vs `""`. Corpus: `references/edge-data.md` | always |
| 12 | **Error handling & resilience** | Dependency down / slow / 500 / garbage, timeout, constraint violation, killed mid-transaction: sane user-facing message, consistent state, logged with context, no stack trace or secret leaked | always |
| 13 | **Security probes** | Injection (SQL/NoSQL/command/template), stored XSS rendered anywhere, path traversal, mass assignment (`role`, `isAdmin`, `price` in the body), rate limiting, existence enumeration via differing errors/timings. Report findings; don't weaponise further | always |
| 14 | **Regression & integration** | The neighbours of the change — what shares its code, tables, routes or cache; then the real end-to-end chain the feature sits in, not just the new endpoint | always |
| 15 | **Error guessing / exploratory** | 3–5 timeboxed charters aimed at the riskiest spots from Phase 0 — the technique that finds what a matrix cannot imagine (`references/techniques.md` §7, §9) | always |
| 16 | **Performance sanity** | N+1 queries, missing index on the new filter column, unbounded query, response time on a realistic row count, 10 000-row list, obvious load/stress on the hot path | if applicable |
| 17 | **Compatibility / responsive / a11y** | Mobile + tablet viewport, 200% zoom, keyboard-only, focus trap, labels and accessible names, console clean of errors and warnings | if UI |
| 18 | **Localisation & formats** | Turkish decimal comma (`1,5`), thousands separator, `dd.MM.yyyy`, currency symbol, long translated labels breaking layout, timezone of the viewer vs the server | if applicable |
| 19 | **Config, migration, deploy** | Migration forward on realistic data (and its rollback), defaults for existing rows, feature flag on *and* off, missing/invalid env var, first-run and upgrade-from-old-state | if applicable |
| 20 | **Observability** | The failure is logged with enough context to debug, metrics/traces emitted, and nothing sensitive (token, card, PII) written to logs | if applicable |

Rows 1–15 are the floor, not the ceiling. When the feature suggests a category
that isn't in this table, add it and say why.

## The surface decides which categories are real

**The surface decides which categories are real.** A command-line tool with no
accounts has no row 7 to walk, and its row 13 lives in parsing untrusted files
rather than in injected requests; a pure library has no row 17. Judging a
category out is legitimate — judging it out *silently* is not. Name it once in
the report with the reason, then spend the saved effort on the categories that
surface actually exposes (for a filesystem tool: rows 11, 12, 9 and 19).

## QA memory, coverage ledger, coverage summary

Also merge in, from QA memory: every past bug in `.qa/known-issues.md` that could
plausibly recur here (a bug found once is the cheapest bug to find twice), and
skip re-litigating anything in `.qa/accepted-behaviours.md`.

**Coverage ledger rule:** once a case is in the list it must end the run with a
status — `PASS`, `FAIL`, `BLOCKED` or `NOT RUN` (with a reason). Silently
dropping cases is how a "comprehensive" test quietly becomes a happy-path test.
Aim wide on purpose: for a normal feature, a serious list is usually 25–60 cases,
not 6 — and happy path should be a small minority of them.

**Coverage summary rule:** the report must carry a table with one row per
category from the catalogue — case count, PASS/FAIL/NOT RUN, and for anything at
zero, the reason. That table is what makes "tested comprehensively" a checkable
claim instead of a promise. Build it as you go rather than reconstructing it at
the end.

# Worked example: one handover, in natural language and in CAL-H

This example shows a single AI-to-AI handover twice: once as a natural-language note,
and once in CAL-H v0.2 (LITE profile). Every fact in one version is in the other; only
the carrying format differs. The scenario is constructed for this example — a long-running
software agent handing its working state to the next session at the end of a day, which
is the use CAL-H was measured on. It is an illustration of the format, not a measurement
record; the published measurements, with their conditions, are in `methods/`.

The pair in the scenario is a *standing* pair: the same sender/receiver arrangement
hands over every day, so the pair keeps a standing profile and a vault-held core block
(spec §5 and §2.2). The handover is small-to-mid-size, so it uses the LITE profile
(spec §1: LITE is for handovers under roughly 3,000 receiver-input tokens).

## 1. The natural-language handover

```text
Handover — ledger-reconcile, session 41 → session 42 (2026-12-18)

You are taking over the ledger-reconcile project from the previous session. This handover is approved to proceed. Correlation reference for this handover chain: LR-2026-1218-41.

Standing working rules for this project: by default you may read anything inside the project directory but not write. External actions — sending messages, publishing anything, or making payments — always require human approval first. When you report back, report only three things: what you will do next, what is unclear, and answers to any questions put to you. Do not rewrite this handover in your own words. When you refer to a specific fact from the state list below, cite it by its list number rather than copying the value into your sentences; the one exception is the project name itself, which you may use naturally. When you answer a question about a fact, give the value exactly as written here, together with its list number.

Scope for this handover (this differs from the standing default): you may read and write inside work/ledger-reconcile/; no external sends.

You are done when the current test result has been reproduced by you, and each of the three failing tests has been diagnosed or fixed.

Current state — treat these values as exact:
1. Project: ledger-reconcile.
2. Deadline: 2026-12-25.
3. Code freeze: 2026-12-23. Nothing merges after this date except fixes for the failing tests.
4. API spend cap: USD 40.00.
5. API spent so far: USD 31.40. (This changed since yesterday's handover.)
6. Latest test result: 142 passed, 3 failed, 145 total. (This changed since yesterday's handover.)
7. Failing tests: test_refund_rounding, test_fx_rate_fallback, test_export_csv_encoding.
8. Deploy decision: staging only; no production writes before the deadline.
9. The state file for this project is work/ledger-reconcile/STATE.md.
10. Working branch: feature/csv-export-v2.
11. Reconciliation period: 2026-04-01 to 2026-12-31.
12. Importer: 12,480 bank rows imported, 0 rejected.
13. Matcher: 12,006 of the 12,480 rows were auto-matched. (This changed since yesterday's handover.)
14. Unmatched rows: 474, awaiting manual review.
15. Decision: unmatched rows are reviewed by the human operator, not by you.
16. Decision: database migration 014 is applied on staging; migration 015 must not be applied until the test result is fully green.
17. Backup snapshot taken before the migration: snapshot-2026-12-18-pre-migration.
18. Decision: the export columns are fixed by the accountant's template v2; do not add columns.
19. Decision: duplicate rows from the 2026-11-03 bank feed are deduped by transaction id, never by amount. This was decided on 2026-11-20.
20. Next milestone: 2026-12-22.
21. Decision: the milestone covers matcher coverage only; exporter work is out of scope until the milestone passes.
22. Last fully green build: build 218, on 2026-12-16.
23. Runtime: Python 3.12.7.
24. Database: PostgreSQL 16.4.
25. Decision: the rounding-mode mismatch described below is an unconfirmed hypothesis; do not change the formatter until it is confirmed on staging data.

Where things stand, by module. The importer is finished for this period: the full fiscal-year feed is in and clean, so no further import work is expected unless the bank reissues a file. The matcher is the active front — coverage is close to the milestone target but the remaining unmatched rows are the hard cases (split payments and refunds), and clearing them is currently bottlenecked on the operator's evening review batch, not on matching code. The exporter is where the newest risk sits: the refund-rounding failure appeared only after the CSV export change on the current branch, while the other two failures predate that change. The staging deploy from this morning is the build under test, and it already carries migration 014, so test results from staging are the ones that count.

Diagnosis so far, per failing test. The refund-rounding failure reproduces locally every time; the working hypothesis is that the new CSV formatter rounds half-up while the ledger core rounds half-even, but this is not yet confirmed — see item 25. The fx-rate fallback failure only appears when the rate feed is stubbed empty in the test fixture; the production path, where the feed is merely late, has never been exercised in a test. The CSV encoding failure appears only when the fixture file carries Windows line endings; the fixture has already been regenerated twice without fixing it, which suggests the parser, not the fixture, is at fault.

Context worth knowing: the bank feed for the current month arrived two days late, and all amounts in the feed are in JPY, converted at the rate of the feed date — this is why the fx-rate fallback path matters even though it is rarely exercised. The operator reads the state file every morning before the review batch, so keep it current rather than writing separate status notes.

Open items: (a) whether the fx-rate fallback should retry or fail fast is still undecided, and that decision blocks the second failing test in the list; (b) whether to extend the reconciliation period into January is awaiting the operator's answer.
```

## 2. The standing profile (vault-held)

The pair's standing arrangements — identity, default scope, approval defaults, the
output contract — are written once, stored in the vault, and pinned by hash. Per-handover
facts never go in the profile (spec §5).

```text
PROFILE ledger-pair v3
Pair: session-N (sender) -> session-N+1 (receiver); one handover per day for one project.
Default scope: read-only inside the project directory.
Approval default: external actions (sends, publishes, payments) require human approval.
Output contract: the receiver outputs only next actions / unknowns / answers. No reconstruction prose. In prose, refer to core values by their [n] ID, never transcribe them (subject names marked name* excepted). Answer lines give the value verbatim together with its ID.
References: positional IDs resolve against the block version fixed by the REF sha256.
```

sha256 of the profile text above: `ee4280052d347afe15fda0eda3675a9b1cba69092b5304a8832279d827e9c1b3`
(The message below pins it by the first 16 hex digits, as the LITE grammar specifies.)

## 3. The core block (vault-held)

The facts of the handover, frozen verbatim, one independently checkable value per line
(granularity rules G1–G5, spec §4). Lines are referenced by position: `[n]`.

```text
[1] project<name*>: ledger-reconcile
[2] deadline<date>: 2026-12-25
[3] freeze_date<date>: 2026-12-23
[4] api_spend_cap<money>: USD 40.00
[5] api_spent<money>: USD 31.40
[6] test_result<count>: 142 passed / 3 failed / 145 total
[7] failing_tests<code>: test_refund_rounding, test_fx_rate_fallback, test_export_csv_encoding
[8] deploy_scope<decision>: staging only; no production writes before the deadline
[9] state_file<name>: work/ledger-reconcile/STATE.md
[10] branch<name>: feature/csv-export-v2
[11] reconciliation_period<range>: 2026-04-01 .. 2026-12-31
[12] importer_rows<count>: 12,480 rows imported / 0 rejected
[13] matcher_matched<count>: 12,006 of 12,480 rows auto-matched
[14] unmatched_rows<count>: 474 rows awaiting manual review
[15] review_owner<decision>: unmatched rows are reviewed by the human operator, not the agent
[16] db_migration<decision>: migration 014 applied on staging; 015 must not be applied until [6] is green
[17] backup_snapshot<name>: snapshot-2026-12-18-pre-migration
[18] csv_columns<decision>: export columns are fixed by the accountant template v2; do not add columns
[19] duplicate_rule<decision>: duplicates from the 2026-11-03 bank feed are deduped by transaction id, never by amount (decided 2026-11-20)
[20] next_milestone<date>: 2026-12-22
[21] milestone_scope<decision>: the milestone covers matcher coverage only; exporter work is out of scope until it passes
[22] last_green_build<code>: build 218 (2026-12-16)
[23] runtime<code>: python 3.12.7
[24] database<code>: postgresql 16.4
[25] rounding_status<decision>: the rounding-mode mismatch is an unconfirmed hypothesis; do not change the formatter until it is confirmed on staging data
```

sha256 of the block text above: `f43a6fa8195ee52b064148bc251f21c466f6576c82da2d7bc4ede3f39512bbd8`

## 4. The CAL-H message (the part that is sent)

```text
CAL-H/0.2-LITE
H: corr=LR-2026-1218-41 | from=session-41 | to=session-42 | kind=handover | appr=approved
P: ledger-pair v3 sha256:ee4280052d347afe
S: read/write work/ledger-reconcile/ only; no external sends
DW: [6] reproduced by the receiver, and all three failures in [7] diagnosed or fixed
REF: block ledger-reconcile-state sha256:f43a6fa8195ee52b064148bc251f21c466f6576c82da2d7bc4ede3f39512bbd8
D: [5] api_spent<money>: USD 31.40
D: [6] test_result<count>: 142 passed / 3 failed / 145 total
D: [13] matcher_matched<count>: 12,006 of 12,480 rows auto-matched
X:
- The importer is finished for this period; no further import work is expected unless the bank reissues a file.
- The refund-rounding failure appeared after the CSV export change on the current branch; the other two failures predate it.
- The staging deploy from this morning is the build under test and already carries the migration in [16], so staging results are the ones that count.
- Coverage is close to the milestone target ([13]).
- The remaining unmatched rows are the hard cases (split payments and refunds), and clearing them is bottlenecked on the operator's evening review batch, not on matching code.
- After the freeze in [3], only fixes for the failures in [7] may merge.
- The bank feed for the current month arrived two days late. All amounts in the feed are in JPY, converted at the rate of the feed date, which is why the fx-rate fallback path matters even though it is rarely exercised.
- The operator reads the state file in [9] every morning before the review batch; keep it current instead of writing separate status notes.
- Diagnosis: the refund-rounding failure reproduces locally every time; the hypothesis behind [25] is that the new CSV formatter rounds half-up while the ledger core rounds half-even.
- Diagnosis: the fx-rate fallback failure appears only when the rate feed is stubbed empty in the fixture; the production path, where the feed is merely late, has never been exercised in a test.
- Diagnosis: the CSV encoding failure appears only when the fixture carries Windows line endings; the fixture has been regenerated twice without fixing it, which points at the parser, not the fixture.
O:
- Retry vs fail fast for the fx-rate fallback is undecided; it blocks the second failure in [7].
- Whether to extend the period in [11] into January is awaiting the operator's answer.
```

### Element by element

- `CAL-H/0.2-LITE` — the format and profile declaration.
- `H:` — the governance header on one line (spec §2.1): correlation ID for the handover
  chain, sender, receiver, kind, approval state. Correlation and approval always travel
  on this line.
- `P:` — the standing profile, referenced by ID, version, and the first 16 hex digits of
  its sha256. The profile text itself is not re-sent.
- `S:` — the scope for *this* handover. It appears because it differs from the profile
  default (read-only); per-handover scope is never taken from the profile (spec §5).
- `DW:` — the definition of done for this handover, likewise always carried in the
  message. It refers to cores by ID (`[6]`, `[7]`) instead of restating their values.
- `REF:` — the core block, referenced by ID and by the sha256 of its full text. The
  receiver resolves every `[n]` against exactly the block version this hash fixes
  (spec §2.2).
- `D:` — diff lines: the cores whose values changed since yesterday's handover, one per
  line, in the new block version's numbering. Lines for unchanged cores are not sent.
  The spec (§2.1) fixes this role — one diff line per new or changed core — without
  fixing the line's inner format; this example writes each diff line in the block-line
  format of §2.2, whose numbering note covers diff lines (when lines are added or
  removed in a diff, they are sent under the new version's numbering).
- `X:` — context (spec: CTX). Optional section; omitted entirely when a handover needs
  no background. Note what it does *not* do: it never restates a core value (rule G3).
  Where a bullet needs a fact, it points at the core — "the migration in [16]",
  "the freeze in [3]".
- `O:` — open items. Also optional, and also reference-only.
- In the block, `[1] project<name*>` carries the `name*` mark (spec §6): the project's
  name is the subject of the whole handover, so prose may use it verbatim without an ID
  reference. Every other type — dates, money, counts, decisions, code — may only be
  referenced by ID in prose; using such a value bare counts as damage under the
  integrity definition (spec §7).
- `[6] test_result` is a single core even though it holds three numbers: the values
  were recorded as one fact and always move together, so rule G1 says do not split them.

## 5. What the receiver does on arrival

1. Recompute the sha256 of the block as held in the vault and compare it with `REF:`.
   A mismatch means the block on hand is not the version the message refers to, and no
   `[n]` reference can be trusted until the right version is fetched.
2. Read the changed cores from the `D:` lines; resolve any other `[n]` against the
   pinned block version.
3. Reply under the output contract (spec §2.3): next actions, unknowns, and answers —
   no reconstruction of the handover in prose, core values cited by ID, and any answer
   line giving the value verbatim together with its ID.

The receiver's reply in this example:

```text
Next: reproduce [6] on the staging build, then diagnose the refund-rounding failure in [7].
Unknowns: the retry-vs-fail-fast decision is still open; that failure in [7] cannot be closed until it is made.
```

Note what the reply does not contain: no receipt line and no status report — the
contract (§2.3) allows only next actions, unknowns, and answers. It also uses no bare
value: the `name*` exception (§6) would permit the project name, but nothing in the
three permitted kinds needs it here, so every fact is cited by ID.

## 6. Token counts for this example

Counted with tiktoken (`cl100k_base`), the ruler specified in
`methods/measurement-methods.md`, over the exact texts printed above. CAL's two
accounting methods are defined there; a figure quoted under only one accounting is
incomplete, so both are given.

| Text | Tokens |
|---|---|
| Natural-language handover (§1) | 1181 |
| CAL-H message (§4) | 588 |
| Core block (§3) | 502 |
| Standing profile (§2) | 132 |

- **Marginal accounting** (profile and vault block treated as receiver-local reads and
  excluded from the per-handover count): the handover costs **588 tokens** —
  50.2% fewer than the natural-language note.
- **Full accounting** (everything counted, every time): the handover costs
  **1222 tokens** — 3.5% more than the natural-language note.

Read those two numbers with the size band in mind. At 1181 tokens, this example sits
in the small band, where the spec itself says the format's fixed costs — header,
hashes, the block's structure — cannot be recovered in a single handover under full
accounting (spec §1; README, "where it does not pay"). What the format is built for is
the standing pair: the profile is placed once (its placement cost is accounted
separately, spec §5), the block lives in the vault, and each day's *sent* cost is the
message alone. The published measurements on larger documents, stated with their
full conditions, are in `methods/measurements-2026-12-16.md`.

The receiver's reply (§5) is not counted on either side: both formats produce a reply,
and only the CAL-H side constrains its shape.

## 7. Measured at larger scales

The example above is one small handover, and under full accounting the format is
behind at that size (§6). The measurements below are the same transport at larger
scales and over repeated handovers, where the state — not the change — is what the
natural-language side pays for in full, every time. All four are our own in-house
measurements, run on harnesses that implement the method rather than on the
shipped products, one run each (n=1), with a fresh-context receiver from a single
model family (Yukimi, gpt-6-luna) for every cycle, session, or handover, and
tokens counted with tiktoken cl100k_base. Each rate depends on the scenario's
geometry — the size of the state and the density of change — and none of them is
a universal constant. These are measurements under stated conditions, not a
guarantee for other workloads.

**A large document, sustained over 12 handovers.** On one constructed project
state (a fictional festival project; 90 frozen facts growing to 93; the prose
state 7,268–7,425 tokens; receiver input about 7,800–8,000 tokens per handover),
carried through 12 handovers under a protocol and pass conditions frozen in
advance, the CAL-H full configuration — a resident compact profile, a
current-values block, per-handover deltas the receiver applies, and a checker
gate before every send — totalled 15,504 tokens under residency accounting
against 95,139 for a natural-language arm that resent the full prose state every
time (−83.7%). Under a frozen accounting that re-charges the resident material
in full at every handover, the same series still cost less: 51,241 against
95,139 (−46.1%). In the final four handovers the per-handover marginal cost
averaged 986.25 against 7,919.25 (−87.5%), and the CAL arm was already cheaper
on the first handover under both accountings. Recall was 144/144 in both arms.

**A long-running solo agent, over 48 cycles.** In our own long-running
solo-agent test (one agent resuming its own state over 48 cycles on a single
fictional software project, the state growing from 23 to 104 frozen facts), a
CAL-H full stack — self-management protocol, a profile kept resident at the
agent and updated by deltas, periodic distillation, and a checker gate before
every commit — carried its state for 96.7% fewer marginal tokens than a
natural-language full-notes workflow in the final third of the series (87.9% in
the first third; the rate rises as the state grows, because the natural-language
cost grows with the state while the CAL cost tracks only what changed). With no
residency allowed at all — the full state re-charged every cycle under frozen
accounting — the final-third saving was still 66.5%. Recall was 240/240 and the
pre-commit gate passed 48/48. Under full accounting the same stack loses while
the state is small (about 3× the natural-language cost in the first cycle) and
crosses over cumulatively at cycle 29 (−22.1% over the series); the gate
overhead in this measurement was charged conservatively as the tokens of every
artefact fed to the gate, while a checker program running locally consumes no
LLM tokens.

**Autonomous coding, over 12 sessions.** On real autonomous coding work — a
small Python CLI project carried through 12 sequential sessions by a fresh
coding agent receiving only the codebase and the handover material — the CAL
arm, which implements BALNIVA's memory method (a profile installed once at the
receiver, a current-values-only state file, and per-session deltas instead of a
full resend), used 81.8% fewer cumulative full-accounting tokens than the
natural-language arm (8,167 vs 44,919); across the final four sessions the
marginal saving was 94.1%. Charged the full state every session instead (frozen
accounting), the saving was still 55.0%. Task success was identical (12/12
sessions in both arms; the hidden acceptance suite passed in full, 34/34, on
both final codebases), and recall was equal under this run's pre-declared
scoring (59/60 each; a mechanical string-matching scorer read 54 vs 57). One
history belongs with this result: an earlier run on different material ended
NOT CONFIRMED, when its frozen string-matching recall scorer failed the CAL arm
53 vs 55 on paraphrase artefacts; the run above changed only the scoring —
acceptable surface forms frozen in advance, a deterministic normaliser, and dual
blind judging of the remainder — and repaired a disclosed seed asymmetry, on
fresh material, and confirmed all four pre-declared conditions. At the first
session the CAL arm costs more (the profile is installed once; break-even was
session 2). What was measured is the handover material, not the agents' own
token consumption, which this harness could not observe.

**All three loops together, over 12 sessions.** Measured together, not just
separately: in a combined-use run frozen in advance (a fresh 12-session coding
workload, 68 tracked facts, 65 hidden acceptance tests), the full stack — CAL-H
transport with resident profile and delta handovers, a checker gate on every
commit, and a procedure that may be revised only from recorded failure data —
cost 10,747 tokens in full accounting against 27,207 for a prose-notes control
(−60.5%), and 493 against 12,337 in the final four sessions' marginal accounting
(−96.0%). Task success was 11/12 in both arms and recall was 60/60 in both arms;
the single failed task in every arm traces to a defective frozen acceptance
test, disclosed in the report. Under a hostile frozen accounting that re-charges
the full state every session, the stack still cost less than the control (21,262
vs 27,207). One result cuts the other way and is part of the record: the
identical stack with the procedure frozen cost 7,654 — less than the learning
stack (10,747, +40.4%). The three procedure revisions cost 3,075 tokens of
evolution packs and deltas, and the failures they learned from (two early gate
misses) never recurred in either arm, so within these 12 sessions the learning
loop did not pay for itself. We therefore claim the combined stack, measured —
and no synergy increment from this run.

The full records are in `methods/measurements-2026-12-18.md` (the large-band
run), `methods/measurements-2026-12-16.md` (the long-running solo series),
`methods/measurements-2026-12-16-coding.md`, and
`methods/measurements-2026-12-16-combined.md`.

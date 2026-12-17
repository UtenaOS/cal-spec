# Measurement methods — how the published CAL figures were counted

This document discloses the measurement methods behind every figure quoted in the README and in the frozen specifications. It was compiled for publication on 2026-12-15 from the frozen CAL documents (the definition-freeze record and the result records it cites). Where this summary and a frozen document differ, the frozen document governs.

## 1. What is counted

The unit of measurement is the **receiver's total tokens for one handover or one work session**: everything the receiving agent takes in to reconstruct and continue the work (the handover message, blocks read out of the vault, profile reads, and patch round-trips), plus, where stated, the receiver's output. Input and output are also reported separately in the underlying records, because denser input can inflate receiver output — evaluating input alone is not valid.

## 2. Token counting

- Token counts use a single tokenizer across conditions (tiktoken, `cl100k_base`) so that natural-language and CAL conditions are counted with the same ruler, except where API-reported actuals are used and labelled as such (e.g. the dogfooding chain measurement).
- The self-management protocol figures are **intake-based**: they are computed from worklogs of what was actually read and produced. They are a proxy measurement of an agent's total consumption, not a direct observation of a model's internal context.

## 3. The two accounting methods

CAL handovers rely on material the receiver may already hold locally: a standing **profile** (the pair's standing agreements) and **vault blocks** (verbatim fact blocks addressed by sha256). Whether those reads are charged to each handover changes the result, so both accountings are always reported together:

- **Marginal accounting （限界会計）** — profile and vault reads are treated as receiver-local reads and excluded from the per-handover count. The one-time cost of initially placing a profile is accounted separately, and the break-even point (how many handovers recover it) is reported with it.
- **Full accounting （全量会計）** — everything is counted, every time (or the API-reported actual total is used as-is).

A figure quoted with only one accounting is incomplete; the other accounting's value belongs in the same text or immediately next to it. Sensitivity variants outside the declared rules (for example, charging the protocol document's own reading in full to the protocol condition) are reported as sensitivities, not silently folded into either accounting.

## 4. Bands

Results depend strongly on document size, so every figure is reported per **band** of receiver input size: small (under roughly 1,500 tokens), mid-size, and large (over roughly 3,000 tokens). A figure from one band is not a claim about another band.

## 5. Integrity (completeness) — definition P2b′

A frozen core is **intact** when (i) it exists verbatim in a vault block whose sha256 verifies, and (ii) it is undamaged in use. Damage means: (a) the corresponding answer line does not carry the value verbatim together with the correct reference ID, or (b) the value of a core that is not a `name*` core appears in prose without an ID reference. Cores that exist but are unused are intact by their existence. Integrity is reported as intact cores / all frozen cores, over all runs. Integrity measures that the *values* are unharmed; it does not measure the sufficiency of the prose.

## 6. Recall

Recall is measured with a fixed set of questions per sample, fixed before the runs, whose answers must be reconstructed by a receiver starting from zero context. Recall is reported as correct answers / all questions, per condition, across all runs — as averages with run counts, never as a single run's point value.

## 7. Reconciliation loop — how a failed check is handled, and its cap

When a CAL-H handover is checked on arrival and defects are found, the defects are returned to the sender as a list and the handover is repaired in place; in a batch package the return is per item, and the whole package is never re-sent. The loop is capped by rule: if a handover has not converged after **two round trips**, the CAL-H layer is abandoned for that handover and a natural-language summary is carried alongside instead — the handover itself is not stopped. This paragraph states an operating rule of the transport layer, not a measurement result: in the large-band runs behind the published CAL-H figures, the loop never had to fire, because the checked runs passed on first check.

## 8. Ground truth for judgement tasks

For the self-management comparisons, the ground truth (the list of decisive evidence items and correct judgements) was fixed **before** the experiment, and both conditions were scored against it. Missed-evidence counts are reported per condition. A result from a single task and a single trial is reported as such.

## 9. Reporting discipline

- Every published figure carries its band, accounting method, receiver model family, and sample conditions (number of documents, runs per document, whether samples are real internal documents or composed from public information).
- Figures from older versions are never presented as figures of the current frozen version; if an older version's figure is cited, its version is named.
- Where a measurement did not happen (a band, a direction, a model family), the documents say "unmeasured" rather than extrapolating.
- Known confounds and sensitivities are published with the figures they affect.

## 10. What is not published

The checker programs used to score integrity and recall are products (DELNIVA), not part of this publication. Raw internal experiment logs and internal failure data are not published; the frozen documents and this methods note are the public record of what was measured and how.

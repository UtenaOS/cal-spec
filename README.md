# CAL — Common AI Language

CAL is a common language for AI-to-AI handover, defined and maintained by Utena Inc. When one AI hands work to another — or an agent resumes its own long-running work — the handover is usually natural-language prose, and critical facts (numbers, names, constraints, decisions) can be silently altered, dropped, or paraphrased along the way. CAL defines formats in which those facts travel **verbatim**, are referenced by ID or by content hash, and can be **machine-checked on arrival**.

This repository publishes the frozen specification documents. The specification is open; the tools built on it are separate products (see below).

## What is in this repository

| Document | Contents | Status |
|---|---|---|
| [spec/CAL-H-v0.2-spec.md](spec/CAL-H-v0.2-spec.md) | **CAL-H v0.2** — the handover format: verbatim cores, a vault model, two tiers (FULL / LITE), batch wrapping, granularity rules, standing profiles, the `name*` exception, and the integrity definition | Frozen 2026-12-15 |
| [spec/CAL-self-management-protocol-v6.md](spec/CAL-self-management-protocol-v6.md) | **Self-Management Protocol v6** — the working format for a single long-running autonomous agent: state kept in one STATE file, output discipline on the producing side, excerpt-reading on the consuming side, resume rules, evidence-coverage rules | Frozen 2026-12-15 |
| [spec/CAL-D2-design.md](spec/CAL-D2-design.md) | **CAL-D2** — a prose-density module that densifies only the prose (CTX) part of CAL-H | Frozen 2026-12-15 as an **optional module** for steady pairs; not part of the standard CAL-H equipment |
| [methods/measurement-methods.md](methods/measurement-methods.md) | How the published figures were measured: token counting, the two accounting methods, the integrity and recall measures, and reporting discipline | Disclosure document |
| [methods/measurements-2026-12-16.md](methods/measurements-2026-12-16.md) | Measured results update of 2026-12-16: an operating-loop series (30 handovers), a long-running solo series (48 cycles), and a third-learning-loop series (40 handovers), each stated with its full conditions | Dated results file |
| [methods/measurements-2026-12-16-coding.md](methods/measurements-2026-12-16-coding.md) | Measured results update of 2026-12-16: BALNIVA's memory method on a real autonomous coding workload (two runs of 12 sessions each, stated as a pair with their full conditions, including the first run's NOT CONFIRMED verdict) | Dated results file |
| [methods/measurements-2026-12-16-combined.md](methods/measurements-2026-12-16-combined.md) | Measured results update of 2026-12-16: all three learning loops run together in one combined-use measurement (one 12-session coding run, three arms, stated with its full conditions, including the partial verdict — the learning stack did not beat the frozen-procedure stack in this run, and no synergy increment is claimed) | Dated results file |
| [methods/measurements-2026-12-17-compact-profile.md](methods/measurements-2026-12-17-compact-profile.md) | Measured results update of 2026-12-17: the standing profile written in compact form (restored form, 861 → 642 tokens for the profile itself), with a clause-by-clause equivalence audit against the full profile, stated with its full conditions, including the supersession of the earlier compact form and the reason for it | Dated results file |
| [examples/worked-example.md](examples/worked-example.md) | **Worked example** — one handover shown twice, as a natural-language note and in CAL-H v0.2 (LITE profile), with every fact present in both versions; an illustration of the format, not a measurement record | Illustration |

The specification documents are in **English**. This README and the methods document are in English. Frozen versions are never edited in place: any change is issued as a new version under the change procedure recorded in the freeze record, and the public copies note where internal references were removed (see the note at the top of the CAL-H document).

## Current status — read this first

- The specifications above are published as frozen versions, free to read and implement under the license below.
- **No CAL certification exists.** There is no certification scheme, no registry, and no conformance mark at this time. The certification concept is at design stage; Utena's current position is "stage 0", an internal Measurement Lab that measures its own products and traffic with the same yardsticks published here. Nothing in this repository — and no product below — is "CAL certified", and the documents should not be cited as evidence of certification.
- Measured results below are Utena's own measurements, under the stated conditions. They are not results for other workloads, and external-user results do not exist yet.

## Measured results (with their conditions)

All figures in this section are from the frozen measurement records of 2026-12-14/15. A further dated update, from the measurement series of 2026-12-16, is published as [methods/measurements-2026-12-16.md](methods/measurements-2026-12-16.md), [methods/measurements-2026-12-16-coding.md](methods/measurements-2026-12-16-coding.md) and [methods/measurements-2026-12-16-combined.md](methods/measurements-2026-12-16-combined.md), each with its own conditions. A further dated update, from 2026-12-17, on the standing profile's own compact form is published as [methods/measurements-2026-12-17-compact-profile.md](methods/measurements-2026-12-17-compact-profile.md), with its own conditions. Every figure carries its band (document size), accounting method, receiver model family, and sample conditions; figures without their conditions are not claims. The two accounting methods are defined in [methods/measurement-methods.md](methods/measurement-methods.md): **marginal accounting** treats standing profiles and vault blocks as receiver-local reads (not counted per handover); **full accounting** counts everything, every time.

- **CAL-H, mid-size handovers:** 64.3% fewer tokens than natural language under marginal accounting; 33.5% fewer under full accounting. Conditions: 12 previously unused real documents, receiver from a single model family (OpenAI family), 3 runs per document. Integrity of frozen facts: 100% in the measured scope.
- **Integrity:** CAL-H is designed so that whether frozen facts (values, proper names, constraints) arrived verbatim can be checked mechanically. In the measured scopes, integrity was 100%. "Integrity" here means the *values* are intact; it does not measure whether the surrounding prose is sufficient (e.g. whether open questions were picked up).
- **Across model families:** with the sender fixed on Utena's side, receivers from three model families (OpenAI family; Gemini family; an OpenAI-family open-weight model served via Groq) reproduced CAL-H handovers with 100% integrity from the first attempt in all 15 runs, at −59.3% / −60.6% / −59.3% under marginal accounting. Conditions: 3 documents composed from public information, centred on the mid-size band; the Gemini-family result is n=1. The reverse direction (another family as sender), and family differences in the large and small bands, are unmeasured.
- **Self-Management Protocol v6:** on one in-house long-running task (a project inventory where the decisive evidence lay outside the main work), total intake was 50.7% lower than the conventional workflow under the strictest (lower-bound) accounting. This is a *thin* result and we publish its sensitivities with it: under a variant outside the declared rules it is −45.6%, and if the protocol document's own reading is charged in full it is −25.9%. The measurement is intake-based (a proxy), on a single in-house task. On the same task, the conventional workflow missed 4 items of decisive evidence and misjudged all 4; the protocol workflow missed 0. That is a single task and a single trial — evidence, not a reproducibility proof. One step of the protocol is unexercised in this record: VERIFY, the protocol's final recovery step (a full re-read), was never triggered during the measurement rounds behind this result (rounds 4–7 of the series) — every symptom that appeared was recovered earlier, by going back to primary evidence — so this result does not cover that step, and no later firing is on record.
- **CAL-D2 (optional module):** a further −6.8% against CAL-H v0.2 under marginal accounting only (mid-size −8.4%, large −5.0%, development-type −2.0%); it *loses* under full accounting, because its profile supplement is charged every time. Break-even for the supplement is roughly 3.7 handovers, so it is positioned as an optional module for steady pairs, not a replacement for v0.2.
- **Where CAL-H does not pay:** small single handovers (receiver input under roughly 1,500 tokens) structurally lose to natural language because of fixed costs; the intended form for small items is batching several handovers into one package. Selection of what to carry must follow mechanical rules: in our measurements, free selection by the writer collapsed recall.

## Products built on CAL

The specification is open. The tools are products, sold separately by Utena Inc.; buying them is not required to implement or use CAL.

- **BALNIVA** — a memory-handover protocol product ("make it follow, detect when it breaks, make it fixable"). Kit: https://utena4.gumroad.com/l/bstifq · Pro: https://utena4.gumroad.com/l/zryqic
- **DELNIVA** — token reduction with a verification gate ("Send less. Prove nothing was lost."); its checker verifies handovers, including CAL-H handovers. Kit: https://utena4.gumroad.com/l/vtaxbe · Pro: https://utena4.gumroad.com/l/yxhfur
- **PROVNIVA** — a judged self-evolution loop ("Every change earns its place."). Kit: https://utena4.gumroad.com/l/zalxi · Pro: https://utena4.gumroad.com/l/wbdqds

## License

The documents in this repository are published under the **Creative Commons Attribution 4.0 International** license (CC BY 4.0) — see [LICENSE](LICENSE). The CAL name and any future CAL certification marks belong to Utena Inc.; the license grants no right to claim certification (and, as stated above, no certification exists at this time).

Defined and maintained by **Utena Inc.** (UtenaOS).

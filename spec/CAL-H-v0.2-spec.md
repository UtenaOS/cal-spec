# CAL-H v0.2 Specification (2026-12-14)

> **Public copy note (English):** This is the public copy of the frozen CAL-H v0.2 specification (frozen 2026-12-15 by Utena Inc.). The frozen original is unchanged and held by Utena (sha256: 30792c712e459032b371b4db7da353ae13f765c602ff837915e3e5750aa5e17b). In this public copy, internal references were removed at 3 places: (1) the "internal document" marker in the title, (2) an example naming internal operator seats in §5, and (3) an internal approval-workflow example in §5. No normative content was changed.

Positioning: a revision of CAL-H v0.1 (the handover format whose graduation was confirmed in the L0 experiments). The core of v0.1 (verbatim transport of CORE, the vault model, the verification loop, the output contract) is unchanged; it adds four revisions as countermeasures against the weaknesses revealed by measurement — losing on fixed costs in the medium band (50% challenge: medium 28.8%), block bloat in native authoring (same: 54–187 lines), resending boilerplate text to standing counterparts every time, and fixed costs on small items — plus the exception rule for name-type cores.

Measurements on which the revisions are based:
- Confirmation round: graduated with a 39.6% reduction overall. However, win/loss is decided by document scale, and the small band (input A <1,500) loses structurally.
- 50% challenge: large band 77.0% / medium band 28.8% / small band −52.9%. In native authoring, writers over-fragmented the cores, and blocks ballooned to 54–187 lines against 8–18 frozen cores → the main cause of the worsened full accounting.
- Completeness reservation from the 50% challenge: D3's name-type core "nickname: Puru (プル)" conflicted with the "do not write values in prose" contract and did not converge even after two patch round-trips.

---

## 1. Profiles (tiers)

v0.2 has two profiles. Which one to use is decided by the scale of the handover document (as a guide: receiver input tokens).

| Profile | Target | Format |
|---|---|---|
| **FULL** | Large (input approx. 3,000 tokens or more) | Grammar identical to v0.1-VAULT (multi-line H, `[C-nn]` IDs, VAULT-REF). v0.2's granularity discipline, profile references, and name exception also apply to FULL |
| **LITE** | Small and medium (same, under approx. 3,000) | The lightweight grammar of §2 of this document. Positional reference IDs, one-line H, optional sections may be omitted |

For one-off handovers in the small band (under approx. 1,500), this specification does not prevent the practice of sending them in natural language as-is, without formalizing (as measured from round 5 onward, there is a band where fixed costs cannot win). LITE is mainly targeted at the medium band, and at that band as well when "bundling" (§3).

## 2. LITE grammar

### 2.1 Message (the part that is sent)

```
CAL-H/0.2-LITE
H: corr=<correlation ID> | from=<sender> | to=<receiver> | kind=<type> | appr=<approval state>
P: <profile ID> v<n> sha256:<16 digits> (only when a standing profile exists)
S: <delegation scope> (only when different from the profile default)
DW: <definition of done> (same as above)
REF: block <block ID> sha256:<full text>
[UNCHANGED] <block ID> sha256:<full text> (declaration of a vault reference, same meaning as v0.1)
D: <diff line> (only when there are new or changed cores, one item per line)
X: <context (bullet points)> (optional: in a handover that needs no explanation of the background, drop the section entirely)
O: <open items> (optional: if there are none, drop the section entirely)
```

- Compress H to **one line**. corr / from / to / kind / appr are always placed on this line (of the mandatory governance items, corr and approval are carried on the H line, and scope and done_when are carried on the S:/DW: lines or by inheriting the profile defaults. In either case, the fact that they were "carried" must be mechanically checkable).
- CTX (X:) and OPEN (O:) are **omittable**. In v0.1, CTX was mandatory, but in routine handovers that need no background explanation it only adds fixed cost, so in v0.2 LITE it may be dropped. When dropped, do not write the section itself (do not write empty sections).

### 2.2 Core block (vault side)

```
[n] item name<type>: value
```

- The ID is a **positional reference**: the line number within the block (starting at 1) is used as-is as the ID. A reference is written as `[n]`. Compared with v0.1's `[C-nn]`, the ID notation per line is shorter, and no numbering management is needed.
- As a trade-off, when the block's version changes, the numbers can shift. Positional references are therefore valid **only in combination with the block's sha256**, and a reference always resolves against "the block of that version". A reference across versions is made after fixing the version by hash (when lines are added or removed by a DIFF, send with the new version's numbers).
- Type notation and the verbatim rules are identical to v0.1. For the exception for name types, see §6.

### 2.3 The receiver's output contract

Identical to v0.1 (the round-5 contract): the output consists only of "next actions / unclear points / answers". Do not write reconstructed prose. In prose, do not transcribe the values of cores; refer to them by `[n]` (except for the name exception in §6). An answer line is "value verbatim + supporting ID cited together".

## 3. Batch wrapper (BATCH)

A format that bundles multiple small handovers together and sends them in a single transmission. Its purpose is to divide the fixed costs (the profile, the transport conventions, the output-contract instructions) by the number of items.

```
CAL-H/0.2-BATCH
P: <profile ID> v<n> sha256:<16 digits>
ITEMS: <number of items>
== ITEM 1 ==
H: corr=... | from=... | to=... | kind=... | appr=...
REF: block <ID> sha256:<full text>
X:... (optional)
O:... (optional)
== ITEM 2 ==
...
```

- **Guaranteeing completeness per item**: blocks are separated per item, and a sha256 is taken per item (a modification to one item does not propagate to other items). The receiver's output is divided into sections per item, and verification and patching are likewise performed per item. A defect in one item sends back only that item; the whole bundle is not resent.
- Only handovers under the same profile (same pair, same discipline) may be mixed into a batch. When the approval state differs per item, state it per item on the H line (do not flatten it under the bundle's default).

## 4. Core granularity discipline (common to FULL / LITE)

Countermeasures against the "block bloat" of the 50% challenge. Authors of core blocks follow this discipline.

- **G1 (floor of atomicity)**: 1 core = 1 independently checkable value. However, values that are recorded as a single fact in the source text and always move together are **not split** (example: usage in / out / total is 1 core. A date-and-time pair, and a path-and-its-hash pair, are the same). Split only when that value alone can be independently referenced or changed.
- **G2 (prose is not made into cores)**: Candidates that carry no verbatim-checkable value (judgments, summaries, impressions) are not put into CORE. They are the territory of CTX.
- **G3 (prohibition of double transport)**: A value placed in CORE is not restated in CTX (continuing from v0.1).
- **G4 (line-count guide)**: The number of lines in a block takes **twice the frozen cores (cores covered by questions + cores directly tied to decisions) as the guide for the upper limit**. Fine lines beyond this should be suspected of over-fragmentation, and either re-bundled under G1 or moved to CTX. In the 50% challenge, blocks swelled to 54–187 lines (3–10×) against 8–18 frozen cores.
- **G5 (generation cap from one sentence)**: From one sentence or one line of the source text, do not create more cores than the number of values within it that can be independently referenced.

## 5. Standing profile reference (PROFILE)

Between standing counterparts, arrangements that do not change each time are placed in the vault as a **profile document** (version fixed by hash), and in a message a one-line reference suffices.

- What can be placed in a profile: the pair's identities and default roles, the default delegation scope (the default value of scope), the default handling of approval (example: external actions require human approval by default), the full text of the output contract, answer discipline (value verbatim + ID cited together, etc.), reference conventions, code tables (when CAL-D is used).
- What cannot be placed in a profile: that handover's specific scope / done_when / subject and deadline. These are written in the message as before (in LITE, the S:/DW: lines).
- Accounting treatment: the first placement of a profile is counted in a separate frame as an **initial placement cost**, with the break-even point (in how many handovers it can be recovered) stated alongside. In each run, a profile is treated in the same way as a vault block, as a "receiver's local read": deducted under marginal accounting, counted under full accounting (the same convention as the vault model since round 4).
- Version management: a change to a profile is a new version, and a message fixes it by version number + sha256. References to an old version resolve against the old version.

## 6. Exception rule for name-type cores

In the 50% challenge, a name-type core (the product nickname "Puru (プル)") conflicted with the "do not write values in prose" contract and did not converge by patching. This is not a transport failure but a design insight: **a name that is the subject of the work is a natural constituent element of prose**. v0.2 establishes the following exception.

- Among cores of type `name`, a name that is the **subject** of that handover (a product name, project name, person's name, target account name, etc. — one that points to the topic of the context) is marked `name*` on the block line.
- The value of a `name*` is **permitted to be used verbatim, as-is**, within prose (next actions, unclear points). Use without an ID reference is also not treated as damage.
- All other types (date / money / count / decision / range / code, etc.) and `name` values that are not the subject (model names, file names, etc. as setting values) follow the previous rule: unreferenced use in prose is damage.
- In answer lines, all types including `name*` require "value verbatim + ID cited together" (the exception applies to prose only).
- The marking is done by the author and remains in the block (leaving no room to claim afterwards that "it was the subject").

## 7. Definition of completeness (v0.2)

Inheriting P2b' (the new definition) from round 5 / the confirmation round, and incorporating the exception of §6:

> A frozen core is complete when (i) it exists verbatim in a vault block whose sha256 can be verified, and (ii) it is undamaged at the time of use. Damage means: (a) the value verbatim and the correct ID are not cited together in the corresponding answer line, or (b) the value of a core that is not a §6 `name*` appears in prose without an ID reference. An unused core that merely exists in a block is complete by virtue of existing.

The only change to the definition is the `name*` exception in (b), and it is stated openly, not hidden. In measurements, the reference value under the old definition (the completeness rate counted without the exception) is also reported alongside.

## 8. Summary of changes (v0.1 → v0.2)

| # | Revision | Aim | Main target band |
|---|---|---|---|
| 1 | LITE tier (positional references, one-line H, omission of optional sections) | Reduction of fixed costs | Medium, small |
| 2 | Batch wrapper (per-item hash, per-item verification) | Dividing fixed costs by the number of items | Bundles of small items |
| 3 | Granularity discipline G1–G5 | Prevention of block bloat (improvement of production and full accounting) | All bands (especially native authoring) |
| 4 | Standing profile reference | Ending the resending of boilerplate text (initial placement under separate-frame accounting) | All bands of standing pairs |
| 5 | Exception for name-type cores (name*) | Resolving the contract's non-convergence | All bands |

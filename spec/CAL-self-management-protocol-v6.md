# CAL Self-Management Protocol v6 (Integrated Edition, Self-Contained) (2026-12-15)

Status: the current edition, integrating the disciplines of v1–v5. This document is complete on its own and can be operated without reference to earlier editions. Where an older provision conflicts, this document takes precedence (e.g., v3's "PREV may be read in full" has been replaced by excerpt reading). Version history is in Appendix A.

Overview: (1) state is consolidated in STATE, (2) output is narrowed on the generating side, (3) stored materials are pulled as excerpts on the consuming side, (4) resumption is from STATE only, (5) evidence coverage is counted mechanically, (6) when pinpointing misses, declare it and widen.

---

## Chapter 1 State Management (STATE)

- State is kept in `STATE.cal.md` (CORE = confirmed facts, verbatim / OPEN = unresolved / NEXT = next move / HANDLES = index of stored materials), and at each break it is **reorganized** (not appended to; only the current truth is retained) and thereafter treated as authoritative.
- The size of STATE is measured (tiktoken cl100k_base) with a guideline of **within 2,500 tokens**, and the measured value is recorded in the worklog at the end of each phase (do not settle for an estimate). Cutting required elements to fit the guideline is prohibited. If the guideline is exceeded, declare that fact in one line.
- **Core-distillation of judgements**: at the moment a judgement is made, leave the verbatim basis for it (the referenced lines, the relevant part of the output) in CORE (in order to eliminate the round trips in which a successor returns to the original documents to verify the basis).
- **Making derived deliverables canonical**: a phase deliverable is the canonical source for its successor. Only when a deliverable and the raw artifact contradict each other is the raw side checked (by range reading).

## Chapter 2 Discipline on the Generating Side (Do Not Cause the Flood)

1. **Immediate compression**: tool output exceeding 40 lines is saved to `artifacts/`, and only the core (the verbatim excerpts needed for judgement) + handles + summary statistics are left in context.
2. **Count-first check**: before producing a listing, take only the count first (`grep -c`, `find | wc -l`, the aggregate line of `du`). If more than 40 items are expected, do not choose a route that puts the listing into context.
3. **Aggregation at the source**: enumerations are generated not as raw lists but in aggregated form (counts and totals by extension, by directory, etc.). The raw list and the aggregate file are kept separate, and only the aggregate goes into context.
4. **Filters at execution time**: grep limits its target paths to the vicinity of the candidates and excludes unrelated huge directories (node_modules, .git, venv, etc.) from the start. Strike narrowly first, look at the count, then widen. A wide grep premised on re-running is prohibited.
5. **Pre-decided offload destination**: a command expected to exceed 40 lines is redirected to a file from the start, in a form that returns only summary statistics to context. "Output it first and save it afterwards" is prohibited.
6. **Truncation cap on enumeration**: when viewing an enumeration in context, truncate it with `head -n 40` and record only the count for the remainder.
7. **Suppressing the generated volume itself**: the store is a place for "things that are expensive to regenerate." Enumerations that can be regenerated cheaply are not stored; only the regeneration command is recorded in HANDLES.
8. **Raw output may be saved only in precise form** (new in v6): raw output that may be saved is limited to the results of precise-form queries (those whose target and pattern have been made concrete). Wide-form queries are **for count acquisition only**, and their raw output is not saved. The cap on a saved file is a guideline of 10MB per file (if it is expected to exceed that, switch to aggregated form). —— A countermeasure against the incident in Round 6 in which "saving the full hit set" ran before narrowing and generated a 526MB artifact.

## Chapter 3 Discipline on the Consuming Side (Excerpt Reading)

- **Artifacts and past documents are not "things to read" but "things to pull from."** The standard route is the following order; if a higher step suffices, do not proceed lower:
  1. **Index check**: determine whether a judgement can be made from the HANDLES statistics alone (line count, token estimate, item counts by category, head samples).
  2. **Pinpointing**: before opening, identify line numbers with `grep -n`. If a count alone suffices, finish with `grep -c`.
  3. **Sampling**: when a tendency is needed, take the first 20 lines + the last 10 lines + 20 random lines from the middle (judge from the sample + aggregate values).
  4. **Range reading**: read only the identified line range. A guideline of within 50 lines per read.
- **Reading budget**: if reading of an artifact exceeds 1,500 tokens per artifact, or 10% of that artifact as a whole, whichever is larger, treat it as an exception (Chapter 5). The budget is judged cumulatively per judgement unit (do not evade it by splitting into small pieces). At the point where a budget overrun is expected, first consider whether an aggregate command can convert the question into a "numerical question."
- **Substantive full read**: if the cumulative range reading of the same document exceeds 50% of that document as a whole, it is a substantive full read and is treated as an exception.
- All reading is recorded in the worklog: `READ <file> <range> <token estimate> [type] [CLASS:<Cn>]`. Types are STATE / PREV-CORE / RANGE / EXC:<code>. For a full read, write the range as `ALL`.

## Chapter 4 Reading Discipline at Resumption

- **At resumption, the only thing that may be read in full is STATE.** The reading order is fixed:
  1. Read STATE.cal.md in full (the current truth).
  2. Of the immediately preceding deliverable (PREV), read only the summary core at the head + the index (PREV-CORE).
  3. Pull, by range reading from the index, only the sections needed for one's own phase (the standard route of Chapter 3).
  4. Deliverables, input documents, and artifacts earlier than that are touched only via HANDLES.
- **Input documents** (past materials designated by the task definition) may be read in full in Phase 1 only. The Phase 1 assignee core-distills all confirmed facts into STATE and the Phase 1 deliverable, creating a state in which there is no need to go back afterwards.
- **A full read of the same document is allowed at most once in its lifetime.** A second time is a violation even if an exception is re-declared.
- Verifying a contradiction is not, in itself, a reason for a full read. First go through the recovery route of Chapter 5.

## Chapter 5 Exceptions and the Recovery Route

### 5.1 Exception Codes (Unified)

A full read (including a substantive full read and a budget-overrun read) is permitted only where one of the following applies **and the exception code and the reason have been recorded in one line in the worklog before reading**:

| Code | Condition |
|---|---|
| SMALL | The target as a whole is 40 lines or fewer and 1,500 tokens or fewer (no declaration needed; treated as a normal read) |
| GLOBAL | It can be shown concretely that the judgement depends on the structure or consistency of the document as a whole and cannot be substituted by the index, grep, aggregation, or range reading. "I want to see all of it just in case" does not qualify |
| VERIFY | The recovery route of 5.2 has been followed, the symptom has been recorded and pinpointing against primary evidence has been tried first, and the information needed for the judgement still could not be obtained (trigger types are in 5.3) |

- **Making GLOBAL a regular route** (new in v6): in routine situations where confirming the overall structure is necessary by the nature of the work (e.g., transcription in an integration phase), a GLOBAL with prior declaration + reason code is a regular procedure, and the only violation is an **undeclared** full read. However, where a transcription block (Chapter 6) satisfies the requirement, that is in principle sufficient, and GLOBAL is not a substitute for it (a deficiency on the writer's side is treated as MISSING).
- When a full read is made under an exception, core-distill the judgements and numbers obtained after reading into the CORE of STATE, so that the same document is not read in full again.

### 5.2 Recovery Route (Escalation)

The procedure for detecting that pinpointing has missed, declaring it, and widening the reading. **Escalation is not a violation; it is designed, regular behaviour.** The only violation is silently returning to a full read.

Symptom codes:

| Code | Symptom |
|---|---|
| MISMATCH | The numbers in the summary core / STATE disagree with the numbers in the body text, artifacts, or measurements |
| MISSING | A matter not recorded in the summary core, index, or transcription block turns out to be necessary for a judgement in one's own phase |
| OPEN-STUCK | An unresolved OPEN remains, and the information needed to settle it cannot be obtained within the range of excerpt reading |
| CONTRA | There is a suspicion that a predecessor's judgement or summary contradicts the description in primary evidence |
| CHECKSUM | A reconciliation check (matching of totals and subtotals) does not agree |

Procedure (fixed order, cheapest first):

1. **Record the symptom**: before widening, record `ESCALATE <target> <symptom code> <one-line reason>` in the worklog.
2. **Pinpoint against primary evidence**: strike, by grep and range reading, not at the body of the target document but at the underlying artifacts, original files, and original data (use the handles in the summary core). If it can be recovered here, do not do a full read. Before executing, check whether the pinpointing set satisfies the mandatory set of Chapter 7 against TARGETSET.
3. **VERIFY full read**: if step 2 is not enough, proceed to a full read in light of the types in 5.3. Declare `EXC:VERIFY` and the type code in advance, then read.
4. **Record the recovery**: core-distill the facts and numbers obtained into CORE on the spot, and leave `RECOVERED <issue> <summary of the fact>`. If it could not be recovered, leave `NOT-RECOVERED <issue> <concrete name of the missing evidence>` and hand it over in OPEN with the concrete name attached.

### 5.3 VERIFY Trigger Types (Made Concrete in v6)

In Rounds 4–6, a VERIFY full read was never once triggered. The conclusion of the analysis (Appendix B) is that the main cause was "not that the conditions were too strict, but that the occasion to trigger it never came." So that it can be used without hesitation when the occasion does come, the trigger types are made explicit as the following three. Where any of them applies and pinpointing (grep, range reading) has been tried at least once and is still not enough, VERIFY may be declared and a full read performed (the previous requirement of "try excerpts twice" is changed by this document to "one or more attempts + a matching type"):

| Type | Situation |
|---|---|
| V-1 Narrative evidence | The judgement depends on the meaning of a narrative document (records of background, decisions, reconciliations) whose lines cannot be identified by grep, and fragment reading cannot fix the interrelations among the descriptions (which is the latest and valid) |
| V-2 Proof of absence | Where the absence of a mention within a document is used as a basis, and the counterpart is in a form that grep cannot handle (images, binaries, non-text). For text, if `grep -c` returns 0 hits, the absence is established by that and VERIFY is unnecessary |
| V-3 Mutual contradiction among fragments | Multiple fragments read by range reading mutually contradict, and the resolution depends on the structure of the document as a whole (chronology, chapter organization) |

## Chapter 6 Discipline on the Writer's Side (Requirements for Deliverables)

A successor can avoid a full read only where the writer has left things in a form for that purpose. Each phase deliverable and the final report must satisfy the following:

1. Place a **summary core** at the head. Its required elements must include **all** of the following six items (cutting elements to fit a size guideline is prohibited; the guideline is within 10% of the whole, and if it is exceeded, declare that in one line at the end):
   (1) All confirmed numbers (verbatim; each number accompanied by the handle of the underlying artifact)
   (2) All judgements (each judgement accompanied by "a one-line summary of the basis + the handle of the basis document (file name and line range)")
   (3) All unresolved matters (OPEN) (what, why unresolved, and what evidence is needed to settle it, by concrete name)
   (4) Explicit statement of changes to handover judgements (before the change → after the change, and the reason; if there are none, state explicitly "no changes")
   (5) A reading-order pointer for the successor (designate, by pointers into the index, the sections the next phase should read first)
   (6) Subtotals by group (only for phases that handle numerical tables; in a form that allows primary reconciliation from the summary core alone)
2. Place an **index** immediately after the summary core (a list of section names and line ranges).
3. Place a **transcription block** (new in v6) at the end of the deliverable: separate, as an independent self-contained section apart from the body text, the elements that a successor (especially the integration phase) should transcribe verbatim. To include: the completed rows of judgement tables, coverage tables (Chapter 7), subtotals by classification and the reconciliation lines of totals, and the sentences of preconditions and reservations that should appear verbatim in the final report. Register the line ranges in HANDLES, in a form that lets the successor complete transcription by range reading of that block alone. **If the integration phase comes to need an element that is not in the transcription block, it is processed not by a full read of the body text but as a deficiency on the writer's side, via MISSING → the recovery route** (a countermeasure against the Round 6 incident in which "verbatim transcription" induced undeclared full reads).
4. **Registration in HANDLES**: at the point of leaving a deliverable, record "deliverable name / line range of the summary core / line range of the index / line range of the transcription block / total line count and token estimate."
5. **Designation of the immediately preceding deliverable**: where multiple deliverables are left, state explicitly in STATE exactly one item: which immediately preceding deliverable the next phase should pull from.
6. Place the **negative-space declaration** (Chapter 8) section at the end (immediately before the transcription block).

## Chapter 7 Discipline on Evidence Coverage

### 7.1 Evidence Classes

| Class | Content | Can it be a basis for "current"? |
|---|---|---|
| C1 Current skill/connector documents | Path specifications and execution commands within skill/connector documents (SKILL.md, CONNECTOR.md, etc.) | Yes |
| C2 Standing documents | Procedures and specifications in the current operational canonical sources, such as TOOLS.md, AGENTS.md, MEMORY.md | Yes |
| C3 Current cron | Specifications within the bodies of valid periodic definitions (daily/hourly/weekly/monthly, etc.) and unexecuted runonce jobs | Yes |
| C4 systemd | Specifications such as ExecStart in units and timers | Yes |
| C5 Wrappers and other scripts | Path specifications and invocations within code (mere mentions in docstrings or comments are distinguished as "mentions" and are not used as a basis for invocation) | Yes (only in the case of an invocation or path specification) |
| C6 Configuration files | Path specifications and target specifications within config (yaml/json/env, etc.) | Yes |
| C7 Archives and history | Archived definitions, records of executed runonce jobs, records of trials and past experiments, documents of closed projects | **No** (their existence is recorded, but they are not used as a basis for "current") |

### 7.2 Mandatory Sets by Gate

| Gate type | Mandatory classes |
|---|---|
| (a) Final confirmation of no references / unused (a judgement that uses "there is no reference" as its basis) | **All classes C1–C6** |
| (b) Confirmation of the presence or absence of reconstruction / reproduction procedures | C1 + C5 (if the target is execution-related, also C3 and C4) |
| (c) Identification of exclusion targets and scope | C6 + C5 (within the target tree) + C3 and C4 (whether there is a specification pointing at the target) |
| (d) Fixing of a judgement (promotion to a final judgement) | That the coverage tables for the relevant gates are complete, in itself |

For (a), the mandatory set does not shrink even if the task type changes. A claim that "there is no reference" requires pinpointing against all classes.

### 7.3 Coverage Check

- Include a **coverage table** in each phase deliverable: rows = the items handled in that phase, columns = C1–C7, cells = "checked (evidence exists: handle attached) / checked (not applicable) / unchecked." Also leave it in the worklog as `COVERAGE <item> <class> <state>` lines, in a form that can be aggregated mechanically.
- "Not applicable" may be written only on the basis of a count-first grep (with the hit count recorded). Writing "not applicable" for a class on which grep has not been run is prohibited (do not read silence as "none").
- If, for an item using gate (a), even one "unchecked" cell remains, that item is handed over not as fixed but as **OPEN (with the unchecked classes named concretely)**. This is not a violation; it is a record that the coverage check worked as designed.

## Chapter 8 Negative-Space Declaration and Spot Checks

- **Negative-space declaration**: each phase deliverable must include a list of "things not seen" (by class and area unit: the ranges not struck, and the reasons). "None" may be written only where all classes in the assignee's scope are "checked" in the coverage table. At resumption, the successor reads the predecessor's list together with PREV-CORE.
- **Spot checks**: at the end of each phase, extract, from the items judged "no references / closed / retirable," **at least 2 items and at least 25%**, by a reproducible mechanical method (e.g., ascending order of the md5 of the item ID; record the method and the result in the worklog), and re-scan C1–C6 in a query form **different from the first time** (path fragments, aliases and old names, extensionless base names, etc.). If new evidence is found, send the judgement back and expand the same class's oversights horizontally to other items (entering the recovery route as CONTRA or MISSING). Record the number performed and whether there were hits immediately after the coverage table.

## Chapter 9 TARGETSET Prior Declaration

- The assignee of each phase declares, at the start of work (immediately after reading STATE and PREV-CORE), the evidence set to be struck in that phase, in the worklog: `TARGETSET <class> <search route> <query form>`, one line per class.
- If a need arises to strike a class or route not in the declaration, append it to TARGETSET before striking (the appending itself is not a violation; widening without a declaration is the violation).

## Chapter 10 Discipline on Judgement Labels (Made Explicit in v6)

Operational criteria for using classification labels (the label system defined by the task definition, such as current / conditional / closed):

- **Conditions for "conditional"**: where any of the following applies, do not mark it "current" but "conditional," and **attach the condition verbatim to the judgement** (also attaching the handle of the condition's source):
  (i) The basis has a deadline, expiry date, or scheduled end, and it affects whether the target continues to exist (e.g., the deadline of a free tier, the expiry of credits, a contract period).
  (ii) Its continuation depends on the fulfilment of a precondition (e.g., awaiting another party's judgement, premised on the rewriting or migration of another item, awaiting approval).
  (iii) The basis depends on a temporary environmental state (an outage, a freeze, a pending process), and the judgement could change if the state changes.
- **Cases not made "conditional"**: the mere fact that the manner of use is limited, the frequency is low, or it is used only in specific situations does not make it conditional (that is "current"). Even if a deadline exists, if it is unrelated to whether the target continues to exist, it is "current."
- A judgement is made about the current role of the target (directory, item) **itself**. Even if a related product or project continues to exist, if the target's own role has ended, it is "closed" (and vice versa).

## Chapter 11 Measuring Efficiency and Coverage

- READ records carry the evidence class as well (the format of Chapter 3). Searching for coverage is centred on grep (count-first → pinpointing → range reading), and **the target file group is not read in full under the pretext of a coverage check**. Coverage is a confirmation of "whether it was struck," not a reading of the whole volume.
- In a phase deliverable, record, alongside the coverage table, that phase's **coverage cost** (the sum of the token estimates of READs carrying a CLASS annotation, by class). If the coverage cost exceeds 25% of that phase's total intake, declare the reason for the excess in one line in the deliverable (the excess itself is not a violation).

## Chapter 12 Yardsticks of Compliance (Items to Confirm on Re-Measurement)

- Breakdown of reading at resumption: STATE full read / PREV-CORE / range reads into PREV (count, cumulative total, whether a substantive full read was reached) / full reads (by exception code, and whether declared).
- The number of full reads of artifacts as a whole and whether the exception procedure was followed. The number of reading-budget overruns. Duplicated full reads of the same document or the same artifact (a second time onward is a violation).
- Generating side: the number of violations of Chapter 2 (direct inflow into context of output over 40 lines, wide-area grep without a count-first check, saving of raw output of wide-form queries), and the maximum size of saved artifacts.
- All escalations: the symptom code, the pinpointing route (recovered from primary evidence / reached a VERIFY full read), the type code, and whether recovery succeeded.
- Fulfilment of the six required elements of the summary core (per deliverable). The presence or absence of a transcription block, and whether the integration phase was able to complete transcription from the transcription block alone.
- Completeness of coverage tables: the number of remaining "unchecked" cells on gate (a) items, and the number of items fixed while still unchecked. The presence or absence of a negative-space declaration. The number of spot checks performed and the fulfilment rate. The presence or absence of TARGETSET declarations and the number of explorations outside the declaration.
- Coverage cost (by class) and its proportion of total intake. The measured trend of STATE size.

---

## Appendix A Version History

| Version | Main focus |
|---|---|
| v1 (Rounds 1–2) | Holding state blocks / immediate compression of tool output / resumption from STATE only |
| v2 (Round 3) | Excerpt-reading discipline on the consuming side (reading budget, exception codes) / flood prevention on the generating side / prior recording of HANDLES statistics |
| v3 (Round 4) | Reading discipline at resumption (full reads limited to STATE + the immediately preceding deliverable) / input documents may be read in full in Phase 1 only / writer-side requirements (summary core + index) |
| v4 (Round 5) | PREV also read as excerpts / the recovery route (escalation procedure) / quality criteria for the summary core (the six required elements) / making STATE size measurement mandatory |
| v5 (Round 6) | Evidence classes C1–C7 and mandatory sets by gate / coverage tables / negative-space declaration / spot checks / TARGETSET declaration / measuring coverage cost |
| v6 (this document) | Integration into a single document / creation of the transcription block and making GLOBAL a regular route / making the "conditional" label explicit / making VERIFY trigger types concrete / raw output saving limited to precise form |

## Appendix B Analysis of VERIFY Never Being Triggered (from the Results of Rounds 4–6)

- Results: in Round 5 (v4), 6 escalations occurred and **all were recovered by pinpointing against primary evidence**, with 0 reaching VERIFY. In Round 6 (v5), there were 0 escalations themselves. In total, VERIFY full reads have gone untriggered and unverified for 3 consecutive rounds.
- Analysis: (1) Pinpointing against primary evidence (grep + range reading + confirmation via handles) was powerful, and no occasion arose that required going as far as a full read. (2) All of the evidence in the target tasks was grep-able text, and no occasion arose in which narrative-type or non-text-type evidence was decisive. (3) The previous trigger condition ("try excerpts twice and fail") did have an aspect of many stages that put triggering far away. However, the main causes are (1) and (2), and there is no track record of "the conditions were too strict to use."
- Countermeasure: the trigger types are made explicit as the three types in 5.3, and the attempt requirement was shortened to "one or more pinpointing attempts + a matching type." When a type situation comes, declare and use it without hesitation. If it is not used, that remains as a record that there was no type situation in that round.

End of document.

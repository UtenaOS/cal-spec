# CAL-D2 (Text Density Module) Design

> **Provenance:** CAL-D2 is an optional module of CAL-H, frozen on 2026-12-15. No standalone frozen file exists for CAL-D2: its specification is the design section of the frozen experimental record "CAL-D2 Experimental Results (2026-12-15)". The section below is reproduced verbatim from that record (headings adjusted to document level). Measurement results are not part of the specification; see the README for the measured figures and their conditions.

## Design of CAL-D2 (design decisions worked out on the experiment side)

What is densified, and by what methods:
- **The target is the CTX section only.** The CORE block, DIFF, X lines, OPEN, H, and the output contract are byte-identical to V (verified at build time: the sha256 of the blocks matches between V and D2 across all samples). The core is not touched.
- **The proposition set was fixed identical between V and D2.** In CTX, the same author wrote the same propositions, and D2 densified only their surface. Selection (what is carried) is the same under both conditions; **only the density changes** — a control against the point that made L0.5's cause of failure hard to isolate, namely that it changed "omission by selection" and "change of notation" at the same time.
- Methods (human-readable density. The symbolisation of CAL-D v0.1 is not used):
  - T1 Telegraphic style: omission of sentence endings and polite expressions; noun-ending and dictionary forms; omission of the full stop at sentence end.
  - T2 Omission of particles and connectives: drop は/が/を, について, のため, etc., whose role can be reconstructed from position. Case particles that distinguish meaning (から/まで/より) are kept.
  - T3 Fixed-position structure: one bullet line = [subject][state/result] ([condition]), in a fixed order. The subject is omitted when inherited.
  - T4 The abbreviation table (11 words: 確＝確認 (confirmation), 未確＝未確認 (unconfirmed), 状＝状態 (state), 記＝記録 (record), 実＝実施 (carrying out), 判＝判定 (judgment), 変＝変化 (change), 照＝照合 (collation), 結＝結果 (result), 問＝問題 (problem), 読専＝読み取り専用 (read-only)) is kept **resident on the profile side**, and the shortened forms are used in the body text. Abbreviations are also permitted inside compound words and as verb stems (a convention of telegraphic style).
  - T5 Redundancy removal: removal of cushion words, nominalisations (〜すること), and repeated subjects.
- **The output contract was made completely identical to V, and the D2 profile states explicitly that "output must not be in telegraphic style."** This excludes the effect of the receiver imitating the input and thinning its output, so that if the output side changes, the cause can only be "reading burden" (to directly confirm the cause of L0.5's failure).
- The profile supplement is +310 tokens (601→911, accounted separately as a one-time placement per pair).

Densification results (tiktoken): CTX went from 1,403 to 1,130 tokens in total across all samples (−19.5%; per sample −12 to −28%). Across the whole message, the average was −38.5 tokens per item.

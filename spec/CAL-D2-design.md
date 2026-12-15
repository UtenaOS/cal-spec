# CAL-D2（文章密度モジュール）設計

> **Provenance:** CAL-D2 is an optional module of CAL-H, frozen on 2026-12-15. No standalone frozen file exists for CAL-D2: its specification is the design section of the frozen experimental record 「CAL-D2 実験 結果（2026-12-15）」. The section below is reproduced verbatim from that record (headings adjusted to document level). Measurement results are not part of the specification; see the README for the measured figures and their conditions.

## CAL-D2 の設計（実験側で詰めた設計判断）

密度化の対象と手法：
- **対象は CTX 節のみ。** CORE ブロック、DIFF、X 行、OPEN、H、出力契約は V とバイト単位で同一（ブロックの sha256 が V/D2 で全サンプル一致することをビルド時に確認）。核は触らない。
- **命題集合を V と D2 で同一に固定した。** CTX は同一著者が同じ命題を書き、D2 はその表面だけを密度化した。選別（何を運ぶか）は両条件で同じであり、**変わるのは密度だけ**——L0.5 が「選別の欠落」と「記法の変更」を同時に変えて敗因の切り分けを難しくした点への統制である。
- 手法（人間可読な密度。CAL-D v0.1 の記号化は使わない）：
  - T1 電文体：文末・丁寧表現の省略、体言止め・辞書形、文末の句点省略。
  - T2 助詞・接続の省略：位置で役割が復元できる は/が/を・について・のため 等を落とす。意味を分ける格助詞（から/まで/より）は残す。
  - T3 定位置構造：箇条書き1行＝[対象][状態・結果]（[条件]）の固定順。主語は継承される場合に省略。
  - T4 略号表（11語：確＝確認、未確＝未確認、状＝状態、記＝記録、実＝実施、判＝判定、変＝変化、照＝照合、結＝結果、問＝問題、読専＝読み取り専用）を **プロファイル側に常駐** させ、本文では短縮形を使う。略号は複合語内・動詞語幹としての使用も許可（電文体の慣行）。
  - T5 冗長除去：クッション言葉・名詞化（〜すること）・主語の繰り返しの除去。
- **出力契約は V と完全同一にし、D2 プロファイルに「出力は電文体にしないこと」を明記した。** 受け手が出力を真似て細くする効果を排除し、出力側の変化があれば「読み取り負担」だけが原因になるようにした（L0.5 の敗因の直接確認のため）。
- プロファイルの追補は +310 トークン（601→911、ペアにつき1回の配置として別枠計上）。

密度化の実績（tiktoken）：CTX は全サンプル合計 1,403→1,130 トークン（−19.5%、サンプル別 −12〜−28%）。メッセージ全体では1件あたり平均 −38.5 トークン。

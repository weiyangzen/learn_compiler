# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfscale.s`
Positive encoding tests for `bfscale` with both SME2 and BFScale enabled. It covers 2-register and 4-register grouped-list forms, in both list-single and list-list variants, and verifies exact bytes, canonical disassembly, missing-feature diagnostics, and unknown decoding without SME2. Study note: this is the positive counterpart to `bfmul`; the operand shapes are similar, but `bfscale` enforces destination/source list identity in its legal forms. Risk is mostly around grouped-register pretty-print canonicalization.

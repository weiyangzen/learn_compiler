# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzs.s`
Positive MC coverage for `fcvtzs` on grouped `.s` lists under `+sme2`. It exercises both 2-register and 4-register grouped-list forms, verifies canonical disassembly, and locks byte encodings plus unknown-feature fallback behavior. Important symbols are grouped brace forms like `{z0.s - z3.s}` on both destination and source. Study note: this is another grouped-Z instruction family whose operand grammar resembles `bfscale`/`bfmul`, but with conversion semantics instead of arithmetic.

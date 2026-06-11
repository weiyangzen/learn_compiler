# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histseg.s`
Purpose: positive encode/decode coverage for byte-only `histseg`, with explicit failure without SVE2 and with SME alone. Integration role is SVE2-only feature gating and encoding regression. Study note: only one legal example is needed because the operand form is simple and width space is tiny.

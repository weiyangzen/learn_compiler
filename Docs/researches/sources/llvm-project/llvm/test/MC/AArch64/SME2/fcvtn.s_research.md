# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn.s`
Positive coverage for `fcvtn zN.h, {zM.s, zM+1.s}` under `+sme2`. It uses the standard LLVM MC round-trip harness and a small set of representative register selections to lock encodings and disassembly spelling. The opcode bytes differ from `fcvt.s`, but operand grammar is the same. Study note: this file is best read side-by-side with `fcvt.s` to isolate the narrowing opcode bit changes.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt-diagnostics.s`
Negative parser tests for `fcvt` under `+sme2`. Visible rules are that the source must be a 2-vector `.s` list aligned on an even-numbered register, and the destination is a single `.h` vector; mismatched destination/source element widths are rejected. Integration role is to pin a narrow conversion grammar. Risk is low, but this file is easy to confuse with `fcvtn*`; the distinction is mostly opcode semantics, not operand shape.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt.s`
Positive encoding test for `sqdmlalbt` across legal widths and one `movprfx` adjacency case. It mainly pins opcode bytes and feature requirements for the non-indexed bottom/top variant, with limited operand-shape coverage beyond the shown direct forms.

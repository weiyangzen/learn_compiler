# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalbt-diagnostics.s`
Negative coverage for `sqdmlalbt`, which in this prompt only exercises invalid element widths and predicated `movprfx` incompatibility. That narrower scope suggests the operand surface is simpler than the indexed `...lb/...lt` forms, but the file still anchors assembler diagnostics for the opcode family.

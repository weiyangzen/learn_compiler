# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslb.s`
Positive MC regression for `smlslb`, checking assembly text, exact bytes, feature requirements, and unknown decode when `-sve2` is forced during disassembly. It covers vector, indexed, and `movprfx`-adjacent forms, so it anchors the full encode/decode contract for this subtract-long opcode family.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dup-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dup-diagnostics.s`
Extensive negative coverage for `dup`, checking scalar-source legality, immediate domains per element width, invalid scalar-element operands, out-of-range lane indices, and movprfx restrictions. This is one of the denser parser tests in the subset because `dup` spans several aliasing and encoding subforms.

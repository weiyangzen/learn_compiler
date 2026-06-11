# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-clrbhb.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-clrbhb.s`
Alias-policy test for `clrbhb`, which lives in hint space and becomes mandatory only in later architecture levels. It verifies that assembly is always allowed, but pretty-printing is `hint #22` unless `+clrbhb` or a mandatory architecture level enables the named alias; it also checks disassembler fallback when the feature is hidden. Integration role is printer/disassembler policy rather than parser legality.

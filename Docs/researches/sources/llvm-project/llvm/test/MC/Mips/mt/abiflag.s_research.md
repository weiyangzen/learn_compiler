# Research: sources/llvm-project/llvm/test/MC/Mips/mt/abiflag.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/abiflag.s`
- Purpose/coverage: object-only regression ensuring enabling the MT ASE via `-mattr=+mt` records `MT (0x40)` in `.MIPS.abiflags`.
- Notes: This is ABI metadata coverage for the MT extension. It has almost no source body because the interesting behavior is entirely in the emitted flags.

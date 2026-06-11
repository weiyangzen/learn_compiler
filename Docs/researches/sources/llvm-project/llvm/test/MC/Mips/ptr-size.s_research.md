# Research: sources/llvm-project/llvm/test/MC/Mips/ptr-size.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ptr-size.s`
- Purpose/coverage: DWARF regression asserting `addr_size` is 4 for O32/N32 and 8 for N64.
- Notes: This is debug-info metadata coverage via `llvm-dwarfdump`, not instruction behavior. It ties MIPS ABI selection directly to emitted DWARF unit properties.

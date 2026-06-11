# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32.s`
Same pre-MIPS32 diagnostic theme as the MIPS4 counterpart, but targeted at `-mcpu=mips5`. It ensures `sync` subtype and coprocessor selector restrictions still use the specialized pre-MIPS32 messages. This is narrow but important for preserving ISA-version-specific diagnostics.

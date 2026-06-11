# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32.s`
Single-feature negative test proving `eretnc` is not accepted when the CPU is only `mips32`. The file’s narrow scope makes it a clean ISA-version boundary check for an r5-only instruction.

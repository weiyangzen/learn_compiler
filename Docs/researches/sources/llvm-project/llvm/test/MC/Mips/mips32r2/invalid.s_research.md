# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid.s`
Assembler-semantic rejection test for otherwise-valid ISA mnemonics with bad immediates or forbidden operand combinations: signed/unsigned immediate ranges, `ext/ins` bounds, `jalr.hb` source/destination equality, memory offset widths, `sdbbp/syscall` payload size, and rotate/shift ranges. The visible `FIXME` comments are important study notes because they document constraints not yet fully enforced, so this file is both coverage and gap inventory.

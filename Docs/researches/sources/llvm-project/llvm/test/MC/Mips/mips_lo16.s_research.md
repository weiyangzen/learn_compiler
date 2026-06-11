# Research: sources/llvm-project/llvm/test/MC/Mips/mips_lo16.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_lo16.s`
- Purpose/coverage: regression for PR49821 checking that `R_MIPS_LO16` relocations do not wrap around when the symbol has a large positive addend (`.rodata.str1.1+0x8000`).
- Notes: It compares MIPS32 and MIPS64 relocation printouts from `llvm-objdump -d -r`. Study point: the test couples `%hi/%lo(bar)` source syntax with relocation addend formatting, not just instruction encoding.

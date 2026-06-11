# Research: sources/llvm-project/llvm/test/MC/Mips/elf-N64.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf-N64.s`
N64 relocation production test using realistic PIC-style function code and string access. Important symbols/configuration are `.abicalls`, `.mdebug.abi64`, `%neg(%gp_rel(main))`, `%got_page($str)`, `%got_ofst($str)`, and `%call16(puts)`, with checks for `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, `.../LO16`, `R_MIPS_GOT_PAGE`, and `R_MIPS_GOT_OFST`. Integration role is coverage for N64 relocation packing/triple-reloc formatting; risk is that it asserts presence, not full relocation ordering around all call-site instructions.

# Research: sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho-data.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho-data.s`
Mach-O data relocation suite for absolute symbol pointers, symbol+offset, symbol subtraction, and subtraction+addend. The important globals are `_a`, `_b`, `_ref`, `_ref_offset`, `_sub`, and `_sub_add`, and the file checks both encoded placeholders and `UNSIGNED`/`SUBTRACTOR` relocation pairs as shown by objdump and otool.

# Research: sources/llvm-project/llvm/test/MC/Mips/mips_gprel16.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_gprel16.s`
- Purpose/coverage: regression for bug 14456, ensuring `%gp_rel(symbol)` addends are preserved in emitted `R_MIPS_GPREL16`-using instructions by observing disassembly offsets `0($gp)` and `4($gp)`.
- Notes: Uses `llvm-mc -filetype=obj` and `llvm-objdump -d`, so it validates assembled instruction immediates indirectly rather than relocation dumps. Integration-wise this is a small but important linker-facing correctness test for small-data addressing.

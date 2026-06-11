# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-bmi2.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-bmi2.s`
Purpose: BMI2 coverage for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx` over 32/64-bit register and memory forms. Key expectations: shifts/rotates and `bzhi` are simple 1-uOp register ops with 0.50 throughput; `mulx` is 2 uOps and throughput 1.00; `pdep`/`pext` are 1 uOp register ops with latency 3 but memory forms show different mixed ALU/load pressure. Integration role: keeps AMD Znver4’s specialized scalar bit-manipulation scheduler entries stable. Risk/study note: `mulx` and `pdep`/`pext` are the outliers worth remembering because they diverge most from the generic shift-family behavior.

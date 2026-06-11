# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-bmi2.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-bmi2.s`
Purpose: analogous BMI2 coverage for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`. Important data points: `mulx` is the standout expensive op (`4/5 uOps`, `4/9 cyc`, `1.00 RT` depending on width and memory), `pdep`/`pext` are surprisingly cheap in this model (`1 uOp / 1 cyc / 0.33 RT`), and shift/rotate-without-flags ops are `1 uOp / 1 cyc / 0.50 RT`. Integration role: verifies both scheduler numbers and canonical disassembly suffixes (`mulxl`, `bzhiq`, etc.). Study note: the resource table shows different port mix for `mulxl` vs `mulxq`, so this file is also a width-sensitive port-model guard.

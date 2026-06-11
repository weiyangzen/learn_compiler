# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi2.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi2.s`
- Purpose/integration: checks BMI2 instruction-table entries for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`, with 32/64-bit register and memory-source forms; `mulx` is the most structurally complex case, while shifts/rotates are modeled as cheap 1-uOp register ops with 0.50 throughput.
- Risks/study notes: `mulxl` and `mulxq` are intentionally asymmetric in uOp/resource distribution, so backend changes to multiply lowering can break only one width; `pdep`/`pext` are modeled far cheaper than on some real CPUs, so this file should be read strictly as “LLVM’s Alder Lake schedule contract,” not a hardware-truth benchmark.

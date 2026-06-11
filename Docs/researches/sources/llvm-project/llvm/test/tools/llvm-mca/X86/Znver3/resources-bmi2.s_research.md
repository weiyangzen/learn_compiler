# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-bmi2.s

Source group: `group-007167-ecdd0182365b`
Grouped report: `Docs/researches/groups/group-007167-ecdd0182365b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-bmi2.s`
- Purpose: regression coverage for Zen 3 BMI2 instruction timing/resource tables in llvm-mca.
- Important configuration: same `llvm-mca -mcpu=znver3 -instruction-tables` pipeline. Covered instructions are `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`, each in 32/64-bit register and memory-source forms.
- Important symbols/data: `mulx*` stands out at 2 uOps and 4-cycle latency (8 with memory), while most others are 1 uOp register-only; `pdep/pext` have 3-cycle latency and slower throughput (`1.00` reg, `0.33` mem) than the shift/rotate family.
- Dependencies/integration: validates Znver3 integer scheduling/resource definitions as surfaced through llvm-mca’s report printer.
- Risks: exact per-instruction resource fractions are sensitive to backend table edits; coverage is broad across mnemonic families but shallow on addressing modes and no flag/result semantics are tested here.
- Study notes: almost all work maps to integer ALU resources, with memory variants uniformly adding AGU/LSU/load pressure; `mulx` is the only clearly multiplication-special case in this file.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-bmi1.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-bmi1.s`
Purpose: scheduler regression for BMI1 integer bit-manipulation ops. Important coverage: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across 16/32/64-bit and register/memory forms; `bextr` is the standout at 2 uOps reg / 3 uOps mem, while `tzcnt` has 3-cycle reg latency and 1.00 throughput versus most others at 1-cycle and 0.50 throughput. Dependencies/integration: depends on BMI1 mnemonic aliases and Ice Lake integer scheduler tables. Risks/study notes: resource usage is heterogeneous across instructions, so this file is more diagnostic than many vector files; `bextr` and `tzcnt` are the likely first victims of schedule-model changes.

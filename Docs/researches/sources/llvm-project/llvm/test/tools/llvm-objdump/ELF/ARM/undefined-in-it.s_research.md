# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/undefined-in-it.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/undefined-in-it.s`
Purpose: ensures `<unknown>` instructions inside Thumb IT blocks still consume IT state correctly so later instructions get proper predicates or no predicate. Key setup is assembling with Cortex-M33/FPU but disassembling with `--mcpu=cortex-m3`, making `vldmiaeq` unknown. Integration role is IT-state tracking in the disassembler; risk is state leakage across unknown opcodes, which can poison many subsequent lines.

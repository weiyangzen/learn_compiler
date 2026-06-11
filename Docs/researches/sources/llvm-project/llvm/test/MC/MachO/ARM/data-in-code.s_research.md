# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/data-in-code.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/data-in-code.s`
Purpose: verifies Mach-O `DataInCode` table emission from `.data_region`/`.end_data_region`. It covers plain data plus `jt32`, `jt16`, and `jt8` kinds and checks resulting offsets, lengths, and encoded kinds. Integration role: protects metadata used by disassemblers and runtime tooling to distinguish embedded data from instructions.

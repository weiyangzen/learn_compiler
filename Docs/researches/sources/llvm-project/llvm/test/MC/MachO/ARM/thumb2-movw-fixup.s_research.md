# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movw-fixup.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movw-fixup.s`
Purpose: verifies multiple `movw`/`movt` half relocations to distant `.data` symbols `L1` and `L2`, including pair records and offset handling after a `.space 70000`. Integration role: regression coverage for half-reloc offset computations when targets are large and repeated. Risk: relocation sorting/order and offset fields can break independently of instruction encoding.

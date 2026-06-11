# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-function-relative-load.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-function-relative-load.s`
Purpose: similar to `relax-thumb-ldr-literal.s`, but for `ldr lr, (_foo - 4)` under `.subsections_via_symbols`. It validates the exact relaxed encoding `5FF808E0`. Integration role: protects function-relative constant formation in Thumb-2.

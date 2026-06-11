# Research: sources/llvm-project/llvm/test/MC/MachO/x86_32-optimal_nop.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_32-optimal_nop.s`
Purpose: validates optimal multi-byte NOP emission for `.align` in i386 `__text` with `-mcpu=pentiumpro`. Important symbols/configuration: 1-byte through 15-byte padding cases are checked byte-for-byte, and a final `__TEXT,__const` case proves non-text sections keep literal fill bytes instead of optimized NOP sequences. Integration role: covers alignment filler selection and section-sensitive behavior; risk is changing the NOP recipe table or applying it to non-instruction sections.

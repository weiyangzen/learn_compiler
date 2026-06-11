# Research: sources/llvm-project/llvm/test/MC/ARM/inst-directive-other.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive-other.s`
Purpose: distinguishes how `.short`, `.inst.n`, and `.inst.w` are treated as code vs data across Mach-O/COFF/ELF object formats. Important symbols are `_func`, `bx lr`, `mov.w r0,#42`, and parallel checks against printed assembly and disassembly. Integration role is object-emission semantics for raw instruction directives; key risk is target-format divergence, which this file intentionally captures.

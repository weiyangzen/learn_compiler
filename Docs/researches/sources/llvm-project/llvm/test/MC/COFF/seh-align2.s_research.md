# Research: sources/llvm-project/llvm/test/MC/COFF/seh-align2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-align2.s`
Purpose: tests SEH unwind-data padding when there is exactly one unwind code plus exception-handler data. Important directives are `.seh_stackalloc 24`, `.seh_handler __C_specific_handler, @except`, `.seh_handlerdata`; integration is `.xdata` layout and handler relocation emission, with risk around padding the odd-length unwind-code array before handler RVA/data.

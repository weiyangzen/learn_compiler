# Research: sources/llvm-project/llvm/test/MC/COFF/seh-stackalloc-zero.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-stackalloc-zero.s`
Purpose: negative validation that `.seh_stackalloc 0` is illegal. Integration is SEH directive semantic checking; the rule matters because zero-sized allocations should not produce a real unwind opcode.

# Research: sources/llvm-project/llvm/test/MC/COFF/relax-reloc.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/relax-reloc.s`
Purpose: crash regression for relaxable relocation creation on COFF. Important instructions reference `bar` through `%eax`/`%rip`; integration is relocation-path robustness rather than exact object semantics, with the only risk being backend assumptions imported from ELF/Mach-O relaxation code.

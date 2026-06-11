# Research: sources/llvm-project/llvm/test/MC/COFF/section-sym-err.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/section-sym-err.s`
Purpose: negative test for a symbol being both section leader metadata and a normal label definition in a conflicting way. Important symbols are `foo0`/`foo1`; integration is section-symbol creation and symbol redefinition diagnostics.

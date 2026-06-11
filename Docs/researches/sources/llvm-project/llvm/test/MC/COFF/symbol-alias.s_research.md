# Research: sources/llvm-project/llvm/test/MC/COFF/symbol-alias.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/symbol-alias.s`
Purpose: checks COFF symbol-table entries for aliases to functions/data, including alias-of-alias ordering. Important symbols are `_foo_alias`, `_bar_alias_alias`, `_bar_alias`; integration is alias lowering into symbol table fields, with risk around preserving section/value/storage-class/type while dropping function complex type in the specific `_foo_alias` case visible in checks.

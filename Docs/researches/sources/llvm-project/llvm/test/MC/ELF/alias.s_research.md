# Research: sources/llvm-project/llvm/test/MC/ELF/alias.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/alias.s`
Purpose: broad ELF alias test covering local/global aliases, function-type propagation, alias chains, and suppression of indirect local alias symbols. Important symbols are `foo/bar`, `foo2/bar2`, `foo3/bar3`, `foo4/bar4/bar5/bar6`, `.Llocal1/.Llocal2`; integration is ELF symbol-table alias materialization, with risks around type propagation for function aliases and accidentally emitting temporary local-alias symbols.

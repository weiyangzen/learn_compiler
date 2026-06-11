# Research: sources/llvm-project/llvm/test/TableGen/foreach-leak.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-leak.td`
Scope-leak regression for `!foreach` variables. `A`, `B`, and `C` reuse iterator name `a` in nested contexts and require inner bindings to shadow outer ones cleanly. It protects lexical scoping of foreach variables.

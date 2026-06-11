# Research: sources/llvm-project/llvm/test/TableGen/SuperSubclassSameName.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SuperSubclassSameName.td`
Template-argument shadowing regression test. `Super`/`Sub` and `Super2`/`Sub2` intentionally reuse template parameter names across inheritance to prove resolution stays lexical and does not confuse superclass formals. It is a parser/type-resolution check, not a backend test.

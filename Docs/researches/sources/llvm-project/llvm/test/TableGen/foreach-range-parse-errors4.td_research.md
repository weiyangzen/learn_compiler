# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors4.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors4.td`
Negative parser test for an undefined variable in `foreach`. `foo` must be diagnosed first, followed by “expected declaration in for”, and the parser must not crash. Role is error recovery.

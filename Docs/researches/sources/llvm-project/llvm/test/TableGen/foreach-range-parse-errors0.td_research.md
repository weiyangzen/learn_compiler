# Research: sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors0.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors0.td`
Parser negative test for malformed range syntax `0 -` inside `foreach`. It expects tokenization and “expected integer value as end of range” diagnostics without cascading into unrelated errors. Role is range-parser robustness.

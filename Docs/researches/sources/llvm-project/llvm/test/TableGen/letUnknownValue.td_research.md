# Research: sources/llvm-project/llvm/test/TableGen/letUnknownValue.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/letUnknownValue.td`
Negative test that `let` can only target preexisting fields. Inside an anonymous record, `let abc = []` must report `Value 'abc' unknown!` with caret diagnostics. Role is precise error reporting for bad `let` targets.

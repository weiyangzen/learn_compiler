# Research: sources/llvm-project/llvm/test/TableGen/exists-error-record.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/exists-error-record.td`
Negative guidance test for `!exists`. Passing a record value `a` must fail with the specific suggestion to use `!isa` instead. This improves ergonomics around similarly named reflection operators.

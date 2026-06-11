# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-duplicate-name.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-duplicate-name.td`
Negative intrinsic-definition test for explicit duplicate names. `int_foo0` and `int_foo1` both name `llvm.foo`, and tblgen must emit an error with a previous-definition note. It guards intrinsic namespace uniqueness.

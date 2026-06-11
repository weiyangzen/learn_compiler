# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-manual-name.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-manual-name.td`
Quality-of-diagnostics test for manually specifying the default intrinsic name. `int_foo0` names `llvm.foo0`, matching what tblgen would derive, so a note suggests dropping the explicit name. It is a lint-like behavior check.

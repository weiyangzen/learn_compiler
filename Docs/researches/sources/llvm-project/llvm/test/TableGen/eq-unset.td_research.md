# Research: sources/llvm-project/llvm/test/TableGen/eq-unset.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/eq-unset.td`
Negative regression for comparing `?`. `!eq(?, 0)` inside `Z1` must error cleanly instead of asserting because `!eq` requires typed operands. It specifically guards an `UnsetInit` crash class.

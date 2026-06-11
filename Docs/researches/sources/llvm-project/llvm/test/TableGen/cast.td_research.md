# Research: sources/llvm-project/llvm/test/TableGen/cast.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cast.td`
Positive `!cast<Intrinsic>` test for name-derived instruction patterns. `arith` and `arith_int` build `ADD` variants by concatenating `_ps`/`_pd` onto a base intrinsic name and casting that string to a record. It validates one of the common real-world metaprogramming patterns in target descriptions.

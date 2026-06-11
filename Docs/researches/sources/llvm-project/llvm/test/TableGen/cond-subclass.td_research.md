# Research: sources/llvm-project/llvm/test/TableGen/cond-subclass.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-subclass.td`
Subtype-join test for `!cond`. `EX` chooses between `E1` and `E2` but stores the result in base type `E`, proving that branches of different subclasses can initialize a common supertype. It covers conditional type promotion for record values.

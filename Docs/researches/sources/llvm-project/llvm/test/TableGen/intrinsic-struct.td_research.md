# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-struct.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-struct.td`
Intrinsic backend stress test for multiple return values. It checks enum ordering and long IIT encoding generation for 0, 1, 2, 9, 10, and 257 returns, plus the hard error for 258. This is directly relevant to intrinsic ABI encoding limits.

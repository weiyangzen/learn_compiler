# Research: sources/llvm-project/llvm/test/TableGen/getbit-foldl.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/getbit-foldl.td`
Similar regression for `!foldl` inside bitfield assignment. `word{0}` receives a fold over `val` and `lst`, and the class/def outputs prove symbolic preservation then concrete resolution. This matters for complex bit-assembly expressions.

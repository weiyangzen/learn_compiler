# Research: sources/llvm-project/llvm/test/TableGen/getbit-cond.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/getbit-cond.td`
Regression test for unresolved `!cond` inside a bitfield extraction context. `C<bit val>` assigns `word{0}` from `!cond(val : flag)`, and class output should preserve the symbolic conditional while instantiated `One` resolves it to `1`. It protects delayed evaluation in bit slicing.

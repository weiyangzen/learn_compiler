# Research: sources/llvm-project/llvm/test/TableGen/cond-bitlist.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-bitlist.td`
`!cond` test with mixed literal forms feeding a `bits<2>` result. Class `S<int s>` accepts brace lists, bit literals, ints, and `?` as branch results and confirms correct normalization. It validates branch-type unification for bitvector outputs.

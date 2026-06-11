# Research: sources/llvm-project/llvm/test/TableGen/cond-let.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-let.td`
`!cond` inside `let` bit assignments. `C<bits<3>, bits<4>, bit>` fills slices of `n` using conditional scalars and sub-bitvectors, checking that conditional expressions can drive bitrange assignments and normalize to concrete bits in instantiated defs. This is relevant to encoding-field construction.

# Research: sources/llvm-project/llvm/test/TableGen/list-element-bitref.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/list-element-bitref.td`
Bit-selection test on list elements. `C<list<bits<4>>>` indexes list members and slices their bits, then uses one bit in an `!if`. It validates combined list-index and bitrange semantics.

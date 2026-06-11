# Research: sources/llvm-project/llvm/test/TableGen/UnsetBitInit.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/UnsetBitInit.td`
Bitfield-resolution regression test important to instruction encodings. `A` wires `Inst` bits through unset bits `P/Q` and `src`, and `y/z` test partial bitvector initialization with `?`; the expected output proves variable references are preserved instead of eagerly collapsed to unknowns. This protects backend emitters that rely on unresolved bit-structure for encodings.

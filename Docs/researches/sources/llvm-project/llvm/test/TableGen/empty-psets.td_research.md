# Research: sources/llvm-project/llvm/test/TableGen/empty-psets.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/empty-psets.td`
Negative register-info test for zero pressure sets. A single register class disables `GeneratePressureSet`, leaving no pressure-set data, and tblgen must fail with `RegUnitSets cannot be empty!`. This protects register-pressure model sanity.

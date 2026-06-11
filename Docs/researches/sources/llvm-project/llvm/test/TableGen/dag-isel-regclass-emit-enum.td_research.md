# Research: sources/llvm-project/llvm/test/TableGen/dag-isel-regclass-emit-enum.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-isel-regclass-emit-enum.td`
DAG-isel emission test for large register-class enum IDs. It defines more than 128 `RegisterClass`es and checks that matcher emission encodes small IDs directly but uses multi-byte integer emission for IDs above 127. This protects binary encoding of matcher tables.

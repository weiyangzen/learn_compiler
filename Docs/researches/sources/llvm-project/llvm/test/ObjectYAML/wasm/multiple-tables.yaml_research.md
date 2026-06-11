# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/multiple-tables.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/multiple-tables.yaml`
Purpose: validate multiple table support, including imported table index `0`, defined tables `1..3`, mixed `FUNCREF/EXTERNREF`, exports, and an element segment targeting a nonzero table. Risk: older code paths assuming a single table. Study note: this is the strongest visible index-space example for WASM tables.

# Research: sources/perfetto/src/trace_processor/core/tree/tree_columns.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/tree_columns.h`
Purpose: defines a compact in-memory representation of tree-structured data. `TreeColumns` stores normalized parent pointers plus per-column raw byte data and dense null bitvectors; each `Column` records `StorageType`, `elem_size`, `Slab<uint8_t> data`, and optional `BitVector null_bv`.

Dependencies: storage types, `BitVector`, and `Slab`. Integration role: this is the owned intermediate representation between row-wise dataframe construction and bytecode-driven tree transformation. Risks: raw byte storage pushes type safety to callers; comments state sparse nulls and sort state are intentionally not preserved. Study notes: column names and columns remain positionally aligned, and parent values are row indices, not original ids.

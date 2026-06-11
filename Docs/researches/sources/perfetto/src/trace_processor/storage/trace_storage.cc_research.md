# Research: sources/perfetto/src/trace_processor/storage/trace_storage.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage/trace_storage.cc`
- Purpose: implements storage initialization/destruction and SQL stats logging helpers.
- Important symbols: `TableInitParams`, `table_init_params` template that derives per-table schema metadata from `tables::AllTables`, static `kTableInitParams`, `TraceStorage` constructor/destructor, and `TraceStorage::SqlStats::{RecordQueryBegin,RecordQueryFirstNext,RecordQueryEnd}`.
- Dependencies: dataframe specs, generated table metadata headers, `Variadic`, `StringPool`, and `base::variant_index`.
- Integration role: constructs all table `Dataframe` instances into manual aligned storage in a compact loop, avoiding template-instantiation bloat; also interns variadic type names for later lookup.
- Risks: manual placement-new/destructor logic requires table count and layout invariants to stay aligned with `tables::AllTables`. `SqlStats` uses a bounded deque and silently drops late timing updates for evicted rows.
- Study notes: the notable implementation choice is type-erased contiguous table storage rather than a field-per-table member layout.

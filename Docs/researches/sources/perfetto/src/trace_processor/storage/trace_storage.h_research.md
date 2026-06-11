# Research: sources/perfetto/src/trace_processor/storage/trace_storage.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage/trace_storage.h`
- Purpose: central in-memory storage class for trace processor, exposing interned strings, generated tables, auxiliary side stores, and helper structures.
- Important symbols/configuration: type aliases (`UniquePid`, `TrackId`, etc.), `TraceStorage`, nested `VirtualTrackSlices`, nested `SqlStats`, many typed table accessors, ETM/HPROF side-channel storage, aligned `tables_storage_`, and variadic type-id mapping helpers.
- Dependencies: string pool, generated table forward declarations, `dataframe::Dataframe`, `TraceBlobView`, `Variadic`, stats metadata, and assorted Perfetto container/types headers.
- Integration role: serves as the durable columnar backing store for parsed trace state and query-visible tables. Generated table types are accessed through reinterpret-casts into manually managed storage.
- Risks: the API surface is very large and tightly coupled to generated tables. Manual storage with `reinterpret_cast` depends on `tables::AllTables` ordering and dataframe-compatible layout. `VirtualTrackSlices::FindRowForSliceId` uses `lower_bound`, implying `slice_ids_` must stay sorted by insertion pattern for correctness.
- Study notes: this header is the schema hub for trace processor internals; most higher-level trackers/parsers eventually write through one of these accessors.

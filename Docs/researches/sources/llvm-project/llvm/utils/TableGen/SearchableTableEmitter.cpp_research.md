# Research: sources/llvm-project/llvm/utils/TableGen/SearchableTableEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/SearchableTableEmitter.cpp`
- Purpose: `-gen-searchable-tables` backend that emits generic constexpr tables plus lookup functions, using either dense direct indexing or binary search.
- Important symbols/configuration: `GenericEnum`, `GenericField`, `SearchIndex`, `GenericTable`; core helpers `primaryRepresentation()`, `compareBy()`, `parseSearchIndex()`, `collectEnumEntries()`, `collectTableEntries()`, `emitLookupFunction()`.
- Dependencies: optional `CodeGenTarget` for `Instruction`/`Intrinsic` handling, `CodeGenIntrinsics`, `MapVector`, `DenseMap`, `Record` parsing.
- Integration role: supports modern `GenericEnum`/`GenericTable`/`SearchIndex` records and legacy `SearchableTable` subclasses; emits `GET_<GUARD>_DECL` / `GET_<GUARD>_IMPL` blocks and trailing `#undef`s.
- Risks: unsupported field types or bad `TypeOf_*` annotations are fatal; case-insensitive string handling forbids primary-key string lookups and forces secondary indices; dense direct lookup only applies to single-field contiguous numeric/enum/instruction keys; instruction ordering explicitly does not fully handle predefined instructions.
- Study notes: secondary indices are emitted as `{key..., _index}` arrays pointing back into the primary table; enums default to sorted-name numbering when no explicit value field is provided; legacy searchable tables derive lookup methods from `SearchableFields`.

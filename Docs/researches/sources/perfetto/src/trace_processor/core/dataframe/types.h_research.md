# Research: sources/perfetto/src/trace_processor/core/dataframe/types.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/types.h`
- Purpose: defines low-level physical dataframe representations: indexes, storage buffers, null overlays, specialized storage, and complete `Column`.
- Important symbols: `Index`, `Storage` with typed `FlexVector` alternatives plus `Id` pseudo-storage, `NullStorage` (`NonNull`, `SparseNull`, `DenseNull`), `SpecializedStorage::SmallValueEq`, and `Column`.
- Dependencies: built on `StorageType`, `Nullability`, `SortState`, `DuplicateState`, `BitVector`, `FlexVector`, `Slab`, and `StringPool::Id`.
- Integration role: this is the ABI-like substrate the dataframe and interpreter layers operate over. `Storage::data()` exports raw pointer variants; `NullStorage` exposes null bitvectors and optional prefix-popcount support for sparse null access.
- Risks: `Id` columns have no backing buffer and are represented by a null `IdDataTag*`, so generic code must branch correctly. `SparseNull::prefix_popcount_for_cell_get` is documented as unsuitable for mutation paths. Several switch defaults are fatal if type variants drift.
- Study notes: `SpecializedStorage::SmallValueEq` is the main optimization hook visible here, targeting sorted, non-duplicate, small-range equality lookups.

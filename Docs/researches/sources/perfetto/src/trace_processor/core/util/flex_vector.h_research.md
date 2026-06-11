# Research: sources/perfetto/src/trace_processor/core/util/flex_vector.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/flex_vector.h`
Purpose: aligned, trivially-copyable-only dynamic array with uninitialized growth semantics. It offers `CreateWithCapacity`, `CreateWithSize`, `push_back`, bulk append, `pop_back`, indexed access, `resize`, `shrink_to_fit`, iterators, and a 1.5x growth policy rounded up to `kCapacityMultiple` (64). Storage is a `Slab<T>`, and resizing/growth uses `memcpy` rather than element construction.

Dependencies: logging, utility alignment helper, compiler macros, and `Slab`. Integration role: core storage primitive for interpreter/dataframe utilities where `std::vector` initialization overhead or alignment guarantees are undesirable. Risks: only safe for trivially copyable/destructible types; `CreateWithSize` and growing `resize` leave new elements uninitialized, so callers must fully populate before read. Study notes: capacity alignment is a deliberate performance choice and explains why many higher-level buffers round up in large chunks.

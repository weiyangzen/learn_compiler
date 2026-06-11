# Research: sources/sysprof/contrib/eggbitset/eggbitset.h

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/sysprof/contrib/eggbitset/eggbitset.h`
- Purpose: public header for the `EggBitset` API and iterator ABI surface.
- Important symbols: boxed type macros and declarations, autoptr cleanup, full set/query/mutation API, opaque stack-allocated `EggBitsetIter` with fixed `gpointer private_data[10]`, iterator init/move/access functions.
- Dependencies: `glib-object.h`.
- Integration role: stable consumer-facing contract for code using the helper library; the iterator storage size is ABI-relevant because callers allocate it by value.
- Risks/study notes: `EggBitsetIter` size must remain large enough for `roaring_uint32_iterator_t`; implementation enforces that with `G_STATIC_ASSERT`, so header/layout coupling is deliberate and important.

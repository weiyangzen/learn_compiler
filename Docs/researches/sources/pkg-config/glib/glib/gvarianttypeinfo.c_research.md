# Research: sources/pkg-config/glib/glib/gvarianttypeinfo.c

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gvarianttypeinfo.c`
Purpose: implements private `GVariantTypeInfo` caching and layout metadata used for efficient GVariant serialization/deserialization, especially constant-time tuple member lookup.

- Important symbols: `_GVariantTypeInfo` stores `fixed_size`, `alignment` as “alignment minus one”, and `container_class`; `ContainerInfo` adds `type_string` and `ref_count`; `ArrayInfo` stores `element`; `TupleInfo` stores `members` and `n_members`.
- Static configuration/data: `g_variant_type_info_basic_table[24]` hard-codes primitive type metadata; `g_variant_type_info_basic_chars[24][2]` maps those entries back to one-character type strings without per-entry string pointers.
- Tuple algorithm: `tuple_generate_table()` and `tuple_table_append()` compute `GVariantMemberInfo.{i,a,b,c}` so member start offsets can be derived from the nearest previous variable-sized item with `((prev_end + a) & b) | c`. `tuple_set_base_info()` derives tuple alignment and fixed-size status.
- Dependencies: relies on `gvarianttypeinfo.h`, `glib/gtestutils.h` for assertions, `gthread.h` for `GRecMutex`, `gslice.h` for allocation, `ghash.h` for the global canonicalization table, and `gvarianttype.*` APIs such as `g_variant_type_n_items()`, `g_variant_type_first()`, `g_variant_type_next()`, `g_variant_type_element()`.
- Integration role: central private runtime for sharing container type metadata across all live `GVariant` instances; arrays/maybes share element metadata, tuples/dict entries share precomputed member layout tables.
- Concurrency/lifetime: container infos are interned in global `g_variant_type_info_table`, protected by `g_variant_type_info_lock`; refs are atomic, but insertion/removal is lock-guarded.
- Risks: correctness depends on subtle alignment math and the “one less than power-of-two” encoding; `g_variant_type_info_element()` returns a borrowed pointer; ref/unref behavior differs for basic vs container types; global table teardown in `g_variant_type_info_unref()` assumes no concurrent late users after final removal.
- Study notes: empty tuple `()` is intentionally fixed-size `1` to avoid zero-sized-array pathologies; maybe types are treated like arrays for metadata purposes.

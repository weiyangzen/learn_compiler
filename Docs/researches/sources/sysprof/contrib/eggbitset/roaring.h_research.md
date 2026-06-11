# Research: sources/sysprof/contrib/eggbitset/roaring.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/sysprof/contrib/eggbitset/roaring.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/sysprof/contrib/eggbitset/roaring.h/chunk-cef24c7039b1-00001-of-00002_research.md` |
| 2 | 262144-287015 | `Docs/researches/chunks/sources/sysprof/contrib/eggbitset/roaring.h/chunk-cef24c7039b1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cef24c7039b1-00001-of-00002`

## `sources/sysprof/contrib/eggbitset/roaring.h`

This chunk is the first half of an amalgamated CRoaring 0.2.66 header copied into Sysprof/GTK’s `eggbitset` area. It defines most of the low-level Roaring Bitmap infrastructure: portability macros, container data structures, container operations, dispatch helpers, serialization declarations, and the beginning of the public `roaring_bitmap_t` API.

Important symbols and configuration include `ROARING_VERSION_*`, CPU feature gates (`USEAVX`, `USESSE4`, `USENEON`, `IS_X64`, `DISABLE_X64`, `DISABLEAVX`, `DISABLENEON`), allocation helpers (`roaring_bitmap_aligned_malloc/free`), and performance knobs such as `ARRAY_LAZY_LOWERBOUND`, `DEFAULT_MAX_SIZE`, `LAZY_OR_BITSET_CONVERSION`, and `BITSET_UNKNOWN_CARDINALITY`. Container type dispatch is encoded by integer type codes: `BITSET_CONTAINER_TYPE_CODE`, `ARRAY_CONTAINER_TYPE_CODE`, `RUN_CONTAINER_TYPE_CODE`, and `SHARED_CONTAINER_TYPE_CODE`.

The core data model is three 16-bit-domain container formats under a 32-bit bitmap: `array_container_t` stores sorted `uint16_t` values, `bitset_container_t` stores a fixed 65,536-bit bitmap in 1,024 `uint64_t` words, and `run_container_t` stores run-length pairs (`rle16_t`). `roaring_array_t` maps high 16-bit keys to these containers using parallel arrays of keys, container pointers, and type codes. `roaring_bitmap_t` then wraps a `roaring_array_t`.

The file exposes many inline operations that are ABI and correctness sensitive: binary/galloping search (`binarySearch`, `advanceUntil`), range mutation helpers (`bitset_set_range`, `bitset_reset_range`, `array_container_add_range`, `run_container_remove_range`), membership/rank/select helpers, container conversion, serialization sizing/writing declarations, mixed-type set operations, and generic dispatch wrappers such as `container_and`, `container_or`, `container_xor`, `container_andnot`, `container_not`, and their in-place/lazy variants.

Dependencies are mostly C standard headers plus platform/vector headers. Visible includes include `stdbool.h`, `stdint.h`, `stdlib.h`, `stddef.h`, `string.h`, `assert.h`, and `stdio.h`; platform paths conditionally include `malloc.h`, `x86intrin.h`, `intrin.h`, and `arm_neon.h`. The header also relies on compiler intrinsics or compatibility shims for popcount, bit scans, alignment attributes, inline assembly, and `__builtin_unreachable`.

Integration-wise, this is not just a public declaration header. It contains substantial static inline implementation and dispatch logic, so including it can affect code generation, CPU-specific instruction use, memory layout, and serialization compatibility. The comments repeatedly state byte compatibility with Java and Go Roaring formats, making container layout and serialized sizes important for interoperability.

Risks and sharp edges visible in this chunk: lazy operations can leave bitset cardinality as `BITSET_UNKNOWN_CARDINALITY`, requiring repair before some operations; copy-on-write is explicitly unsafe if mixed inconsistently across bitmaps; many functions assume sorted unique arrays, valid ranges, adequate output capacity, or non-shared mutable containers; several fast append functions are documented as unsafe performance helpers; vector/inline-assembly paths depend on compile-time CPU feature macros rather than runtime dispatch; and some range helpers use inclusive `min/max` while other APIs use half-open `[start,end)` ranges, so off-by-one mistakes are easy.

Study notes: understand the three container representations first, then `roaring_array_t` as the high-key index, then the generic `container_*` dispatch layer. Pay close attention to ownership: many operations may return a different container pointer and type code, and callers often become responsible for freeing either the old or new container depending on the path. For correctness work, inspect lazy cardinality handling, shared-container unwrapping, and serialization/deserialization implementations in the unavailable remainder or companion source.

### Chunk 2: `chunk-cef24c7039b1-00002-of-00002`

## `sources/sysprof/contrib/eggbitset/roaring.h`

This chunk is the public C API declaration surface for Roaring bitmap operations. It exposes construction, copying, set algebra, mutation, range operations, serialization formats, iteration, rank/select queries, statistics, and memory management for `roaring_bitmap_t`.

Purpose: define ABI-facing functions and inline helpers for manipulating compressed 32-bit integer sets. The API is allocation-heavy for non-inplace operations and consistently documents when the caller owns returned memory.

Important symbols:
- `roaring_bitmap_of`, `roaring_bitmap_copy`, `roaring_bitmap_overwrite`, `roaring_bitmap_free`
- Set operations: `and`, `or`, `xor`, `andnot`, plus inplace and cardinality-only variants
- Batch operations: `roaring_bitmap_or_many`, `roaring_bitmap_or_many_heap`, `roaring_bitmap_xor_many`
- Mutation: `add`, `add_checked`, `add_many`, `remove`, `remove_checked`, `remove_many`
- Range helpers: `roaring_bitmap_add_range`, `remove_range`, closed-range variants
- Queries: `contains`, `contains_range`, `get_cardinality`, `range_cardinality`, `is_empty`, `equals`, subset checks
- Compression/memory: `run_optimize`, `remove_run_compression`, `shrink_to_fit`
- Serialization: native, portable, safe portable, size probes, and frozen zero-copy view APIs
- Iteration: callback iteration and `roaring_uint32_iterator_t` stateful iterator API
- Rank/select/min/max/statistics APIs

Dependencies visible in the chunk:
- Internal container access helpers: `ra_get_index`, `ra_get_container_at_index`, `container_contains`
- Internal storage member: `r->high_low_container`
- Types defined elsewhere: `roaring_bitmap_t`, `roaring_iterator`, `roaring_iterator64`, `roaring_statistics_t`
- Standard C integer/bool/size types: `uint32_t`, `uint64_t`, `uint16_t`, `uint8_t`, `int32_t`, `size_t`, `bool`

Integration role: this header is likely consumed by EggBitset/Sysprof code as a vendored Roaring Bitmap interface. Because it includes inline implementations like `roaring_bitmap_contains`, callers compile against internal layout assumptions, so changes to `roaring_bitmap_t` or `high_low_container` affect ABI/API compatibility.

Risks:
- `roaring_bitmap_add_range` and `remove_range` accept `uint64_t` bounds but cast to `uint32_t`; ranges above `UINT32_MAX` or with `max - 1` overflow semantics need caller discipline.
- `roaring_bitmap_portable_deserialize` is explicitly unsafe without a byte limit; prefer `roaring_bitmap_portable_deserialize_safe`.
- Frozen serialization is platform/layout dependent, endian-sensitive, requires 32-byte alignment, and depends on exact buffer length.
- Lazy OR/XOR APIs require `roaring_bitmap_repair_after_lazy`; missing that step can leave cardinalities or containers inconsistent.
- Inplace APIs document aliasing constraints inconsistently: `and_inplace` allows `x1 == x2`, while `xor_inplace` and `andnot_inplace` require distinct operands; `or_inplace` has a TODO about aliasing.
- Iterators become invalid if the underlying bitmap is modified.

Study notes:
- Treat this chunk as the high-level contract for bitmap behavior, ownership, and binary serialization.
- Pay special attention to native vs portable vs frozen serialization: they serve different compatibility/performance goals.
- The inline `contains` path shows the core layout model: high 16 bits select a container, low 16 bits query within that container.
- Iterator state stores both global bitmap position and container-local position, including special handling for run containers.

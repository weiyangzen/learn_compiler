# Research: sources/valgrind/drd/drd_bitmap.h

## Purpose
`drd_bitmap.h` defines the sparse bitmap representation and hot inline operations used by DRD to track memory reads and writes. It is performance-critical because load/store instrumentation consults these helpers frequently.

## Important APIs/Data Structures
The file defines address-splitting constants such as `ADDR_IGNORED_BITS`, `ADDR_LSB_BITS`, `ADDR_LSB_MASK`, `BITMAP1_UWORD_COUNT`, and `BITS_PER_BITS_PER_UWORD`. Core structures are `struct bitmap1` with read/write UWord arrays and `struct bitmap2` with an address key, `recalc` flag, and `bitmap1`. Inline APIs compute address parts, set/clear/test low-level bits, manage second-level bitmap lookup/insert/remove, update a small cache, and perform aligned load/store conflict checks.

## Control Flow
Inline control flow starts by mapping an `Addr` into an MSB OSet key and LSB bit index. Cache lookup is tried before OSet lookup. Insert paths allocate a `bitmap2`, initialize or copy its bitmap content, and move the cache front entry. Aligned access helpers set a compact bit range; aligned conflict helpers test write bits for loads and read-or-write bits for stores.

## Dependencies
The header includes `pub_drd_bitmap.h`, Valgrind basics, OSet, and libc helpers. It conditionally includes assertions when `ENABLE_DRD_CONSISTENCY_CHECKS` is enabled and has platform-specific logic to derive the UWord bit width.

## Integration Points
`drd_bitmap.c` provides non-inline range, merge, and lifecycle operations around these helpers. `drd_load_store.c` includes both the header and source directly so the compiler can inline bitmap operations into instrumentation helper code.

## Risks
Platform definitions must keep `BITS_PER_BITS_PER_UWORD` correct; `DRD_(bm_new)` asserts this. `bm0_set_range()` assumes ranges fit within a single UWord. Cache rotation is compiled out, so cache replacement currently behaves as simple front insertion. The static `s_bitmap2_creation_count` in the header is shared with direct inclusion patterns and must not be duplicated into independent translation units casually.

## Test/Build Signals
Builds on each supported architecture validate the bit-width preprocessor branches. Runtime assertions under consistency checks validate address splits, UWord boundaries, and bitmap range sizes.

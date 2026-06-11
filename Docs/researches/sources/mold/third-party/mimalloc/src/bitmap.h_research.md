# Research: sources/mold/third-party/mimalloc/src/bitmap.h

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/bitmap.h`
- Public internal header for the bitmap subsystem, defining `mi_bitmap_field_t`, `mi_bitmap_t`, `mi_bitmap_index_t`, index conversion helpers, and all bitmap function prototypes.
- Important configuration is `MI_BITMAP_FIELD_BITS` and `MI_BITMAP_FIELD_FULL`, derived from `MI_SIZE_SIZE`, which ties bitmap width to machine word size.
- Dependencies are minimal but crucial: it assumes `size_t`, `_Atomic`, and `mi_assert_internal` are already available through included mimalloc headers.
- Integration role is to give arena and other low-level code a compact, index-based API for concurrent bitmaps.
- Risks/study notes: callers must understand the distinction between single-field operations and `_across` operations. The index helpers intentionally encode a global bit position, not a `(field,bit)` struct, which keeps the API small but makes misuse easy if count/range assumptions are wrong.

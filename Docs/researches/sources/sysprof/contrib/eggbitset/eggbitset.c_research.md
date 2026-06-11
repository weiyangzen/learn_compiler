# Research: sources/sysprof/contrib/eggbitset/eggbitset.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/sysprof/contrib/eggbitset/eggbitset.c`
- Purpose: implementation of `EggBitset`, a boxed GLib-friendly bitset abstraction backed by roaring bitmaps.
- Important symbols: boxed type `EggBitset`; refcounted struct holding `roaring_bitmap_t`; API for membership, size/min/max/nth queries, range/rectangle add-remove, set operations (`union`, `intersect`, `subtract`, `difference`), shifts/splice, and iterator boxed type `EggBitsetIter`.
- Dependencies: `glib-object`, local `eggbitset.h`, and direct inclusion of `roaring.c` as the bitmap engine.
- Integration role: reusable low-level collection for Sysprof/GTK-style selection models; Meson builds it as a static helper library.
- Risks/study notes: direct inclusion of `roaring.c` means implementation is compiled into this TU rather than linked separately; some operations (`shift_left/right`, `splice`) copy and rebuild sets, so they are correctness-oriented rather than cheap in-place transforms; API carefully guards integer overflow for range operations.

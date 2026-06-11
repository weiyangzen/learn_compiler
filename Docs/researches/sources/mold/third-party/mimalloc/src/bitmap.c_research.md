# Research: sources/mold/third-party/mimalloc/src/bitmap.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/bitmap.c`
- Provides the concurrent bitmap implementation used by arena allocation and other claim/unclaim workflows.
- Important functions are `_mi_bitmap_try_find_claim_field`, `_mi_bitmap_try_find_from_claim`, `_mi_bitmap_claim`, `_mi_bitmap_unclaim`, `_mi_bitmap_try_claim`, and the `_across` variants for sequences spanning multiple bitmap fields.
- Dependencies are atomic primitives, internal bit-scan helpers (`mi_ctz`, `mi_clz`), stats, and bitmap index helpers from `bitmap.h`.
- Integration role is foundational concurrency infrastructure: arena block allocation, purge scheduling, abandonment marking, and reclaim all depend on these atomic bit operations.
- Risks/study notes: cross-field claiming is the trickiest path and uses partial claims plus rollback/retry. The code is performance-oriented and assumes machine-word atomicity and careful memory ordering; subtle races here would corrupt allocator-global state.

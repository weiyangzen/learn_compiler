# Research: sources/mold/third-party/zstd/lib/dictBuilder/divsufsort.h

Source group: `group-007441-6747c767982e`
Grouped report: `Docs/researches/groups/group-007441-6747c767982e_research.md`

## `sources/mold/third-party/zstd/lib/dictBuilder/divsufsort.h`
Purpose: public header for the bundled suffix-array/BWT implementation.

Important symbols/configuration:
- `divsufsort(const unsigned char *T, int *SA, int n, int openMP)`.
- `divbwt(const unsigned char *T, unsigned char *U, int *A, int n, unsigned char *num_indexes, int *indexes, int openMP)`.

Dependencies:
- None besides standard C inclusion context.

Integration role:
- Consumed by `zdict.c` legacy training path.
- `openMP` flag is part of ABI here, even though actual parallelism depends on `divsufsort.c` build configuration.

Risks:
- Uses `int n`, so callers must remain within signed-int input bounds.
- `A` is optional scratch space for `divbwt`; caller behavior changes based on whether it is supplied.

Study notes:
- The header is minimal; nearly all behavioral detail lives in `divsufsort.c`.

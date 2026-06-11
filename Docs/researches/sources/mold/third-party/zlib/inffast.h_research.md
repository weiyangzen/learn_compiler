# Research: sources/mold/third-party/zlib/inffast.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inffast.h`
Purpose: internal declaration for the fast inflate path. It exports only `inflate_fast(z_streamp, unsigned)` and explicitly warns applications not to depend on it. Integration role is small but central: both `inflate.c` and `infback.c` rely on it as an optimized helper.

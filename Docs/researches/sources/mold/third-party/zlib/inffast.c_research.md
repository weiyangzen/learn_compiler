# Research: sources/mold/third-party/zlib/inffast.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inffast.c`
Purpose: hot-path decoder used when inflate has enough input/output to avoid frequent boundary checks. Important symbol is `inflate_fast(z_streamp, unsigned)`, which locally caches stream/state fields and decodes literals and length-distance pairs with unrolled copy logic and optional window fallback. Dependencies are internal inflate state/types from `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`; study focus should be on buffer assumptions (`avail_in >= 6`, `avail_out >= 258`), distance validation, and overlapping copy behavior, since correctness bugs here are performance-critical and security-relevant.

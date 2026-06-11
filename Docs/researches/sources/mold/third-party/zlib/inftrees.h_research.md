# Research: sources/mold/third-party/zlib/inftrees.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inftrees.h`
Purpose: internal types/constants for decode table generation and lookup. Important definitions are `struct code`, op-value encoding conventions, `ENOUGH_LENS`, `ENOUGH_DISTS`, `ENOUGH`, the `codetype` enum, and the `inflate_table()` prototype. Integration role is shared contract between the table builder and consumers in inflate code; main risk is that changing root-table sizing or `code` semantics requires synchronized updates to bounds and decoder logic.

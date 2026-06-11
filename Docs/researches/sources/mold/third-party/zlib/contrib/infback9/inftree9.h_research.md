# Research: sources/mold/third-party/zlib/contrib/infback9/inftree9.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/inftree9.h`
- Header for the deflate64 Huffman table builder and decode-table representation.
- Important symbols/config: `code` struct layout, semantic encoding of `op` values, `ENOUGH_LENS 852`, `ENOUGH_DISTS 594`, `ENOUGH`, `codetype` enum, and `inflate_table9()` declaration.
- Dependencies/integration: included by both the table builder and the back-inflater implementation.
- Risks/study notes: the comments explain that `ENOUGH_*` are derived from exhaustive search for specific root-table bit sizes; changing root bits in `infback9.c` requires recalculating these constants.

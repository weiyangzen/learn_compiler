# Research: sources/mold/third-party/zlib/inftrees.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inftrees.c`
Purpose: builds canonical Huffman decode tables for inflate. Important symbol is `inflate_table()`, supported by constants `MAXBITS`, `lbase/lext`, `dbase/dext`, and the exported `inflate_copyright` string retained for attribution in binaries. Dependencies are `zutil.h` and `inftrees.h`; study notes are that it validates oversubscribed/incomplete code sets, computes multi-level tables bounded by `ENOUGH_*`, and is a core correctness surface for dynamic-block decoding.

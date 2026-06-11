# Research: sources/mold/third-party/zlib/inflate.c

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inflate.c`
Purpose: main zlib/gzip/raw deflate decompressor and public inflate API implementation. Important symbols include state validation/reset/init (`inflateStateCheck`, `inflateReset*`, `inflateInit*`, `inflatePrime`), core helpers (`fixedtables`, `updatewindow`), the large `inflate()` state machine over `inflate_mode`, and extended APIs like `inflateEnd`, `inflateSet/GetDictionary`, `inflateGetHeader`, `inflateSync`, `inflateCopy`, `inflateValidate`, `inflateMark`, and `inflateCodesUsed`. Dependencies are `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`, optional `GUNZIP`/CRC support, and the internal `struct inflate_state`; risks are state-machine complexity, trailer/header validation branches, compile-time feature switches, and correctness/security sensitivity around bit parsing and match-distance handling.

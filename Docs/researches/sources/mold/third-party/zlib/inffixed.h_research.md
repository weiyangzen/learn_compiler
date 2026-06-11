# Research: sources/mold/third-party/zlib/inffixed.h

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/inffixed.h`
Purpose: generated fixed Huffman decode tables used when `BUILDFIXED` is not enabled. Important data are `static const code lenfix[512]` and `distfix[32]`, which are compiled directly into inflate implementations for fixed-block decoding. Integration role is deterministic precomputed data for `inflate.c`/`infback.c`; risk is essentially maintenance correctness, since any corruption/regeneration mismatch breaks fixed-code decoding.

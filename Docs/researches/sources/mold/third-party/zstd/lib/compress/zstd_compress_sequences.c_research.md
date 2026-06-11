# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.c

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_sequences.c`
- Purpose: implements sequence entropy decisions and FSE sequence bitstream emission for literal-length, match-length, and offset-code streams.
- Important symbols/configuration: `kInverseProbabilityLog256`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`. The code distinguishes `set_basic`, `set_rle`, `set_repeat`, and `set_compressed`, and switches heuristics by compression strategy.
- Dependencies: uses `zstd_compress_sequences.h`, FSE and BIT stream APIs, default normalization tables and symbol bit tables from shared zstd internals, plus workspace-backed normalization/build helpers.
- Integration role: after matchfinders and `ZSTD_seqToCodes()` have produced sequence codes, this file chooses the sequence encoding mode, builds/reuses FSE tables, and serializes the actual compressed sequence stream consumed by decoders.
- Risks: repeat/default/compressed selection is heuristic for fast strategies and cost-based for slower ones; correctness depends on `count`, `codeTable`, and previous tables being consistent. Long-offset handling is especially delicate because it splits offset bits around stream accumulator limits.
- Study notes: the three main phases are cost estimation, table construction, then reverse-order FSE encoding. The low-probability normalization heuristic and the long-offset path are the parts most worth tracing carefully.

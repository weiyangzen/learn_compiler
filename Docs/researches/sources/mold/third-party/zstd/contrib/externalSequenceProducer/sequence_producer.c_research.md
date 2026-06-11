# Research: sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.c

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.c`
- **Purpose / symbols:** Implements `simpleSequenceProducer()`, a toy match finder using internal compressor helpers from `zstd_compress_internal.h`. It hashes 4-byte positions into a fixed table, emits `ZSTD_Sequence` entries when matches satisfy `ZSTD_MINMATCH_MIN` and `windowSize`, and always appends a terminal literals-only sequence.
- **Dependencies / role / risks / notes:** Strongly coupled to zstd internals: `BYTE`, `U32`, `ZSTD_hashPtr()`, `ZSTD_count()`, and sequence layout. Good for studying the external-sequence ABI boundary and what a producer must guarantee. Risk: ignores `outSeqsCapacity`, uses a tiny fixed hash, and is correctness/demo oriented rather than production safe.

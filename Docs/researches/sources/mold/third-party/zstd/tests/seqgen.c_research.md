# Research: sources/mold/third-party/zstd/tests/seqgen.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/seqgen.c`
Purpose: generates synthetic byte streams engineered to stress specific sequence properties: match length, literal length, and offset.

- `SEQ_stream` maintains a small state machine plus an incremental `XXH64` digest over all emitted bytes.
- `SEQ_randByte()` is a deterministic PRNG based on rotations and fixed primes; it drives repeatable stream generation from a seed.
- `SEQ_gen_matchLength()`, `SEQ_gen_litLength()`, and `SEQ_gen_offset()` each emit a structured pattern in resumable chunks, updating `out->pos` and returning remaining bytes to generate.
- `kMatchBytes` is fixed at 128 and is used to create easy-to-find repeated regions for compressors.
- Integration role: utility generator for tests that need controlled compressibility/sequence structure rather than real corpus files.
- Risks: callers must keep passing the same `(type, value)` until the return value reaches zero; violating that contract corrupts the state machine semantics.
- Study notes: the generated patterns are intentionally compressor-friendly, not random workload simulators.

# Research: sources/mold/third-party/zstd/tests/seqgen.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/seqgen.h`
Purpose: public interface for the synthetic sequence generator.

- Defines `SEQ_gen_type`, opaque-ish `SEQ_stream` state layout, `SEQ_outBuffer`, and the APIs `SEQ_initStream()`, `SEQ_gen()`, and `SEQ_digest()`.
- Requires `XXH_STATIC_LINKING_ONLY` and includes `xxhash.h`, since the stream embeds `XXH64_state_t`.
- Integration role: minimal header for other tests to drive resumable pattern generation.
- Risks: `SEQ_stream` is marked “internal state, do not use” but is still structurally public, so external code can accidentally depend on layout details.
- Study notes: the comments describe the accuracy/noise tradeoff for generated target values.

# Research: sources/mold/third-party/blake3/reference_impl/reference_impl.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/reference_impl/reference_impl.rs`
- Purpose: readable Rust reference implementation of the BLAKE3 algorithm, including incremental hashing and extensible output.
- Important symbols: constants for output/block/chunk sizes and flag bits; core functions `g`, `round`, `permute`, `compress`; helper `Output`; state machine `ChunkState`; tree helpers `parent_output`/`parent_cv`; public `Hasher` with `new`, `new_keyed`, `new_derive_key`, `update`, `finalize`.
- Dependencies: only `core::cmp::min`; all algorithmic logic is self-contained.
- Integration role: executable specification used for testing and documentation of the algorithm, not the fastest path.
- Risks: intentionally simple and copies data frequently (`permute`, block-word materialization, stack arrays). It assumes internal invariants via `unwrap`/`try_into`, acceptable for a reference but not defensive against malformed internal use.
- Study notes: this is the best place to understand semantics reflected in the assembly backends: 7 rounds, message permutation between rounds, chunk finalization, and tree reduction via the CV stack.

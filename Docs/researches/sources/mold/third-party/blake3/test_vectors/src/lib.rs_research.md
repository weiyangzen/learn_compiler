# Research: sources/mold/third-party/blake3/test_vectors/src/lib.rs

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/test_vectors/src/lib.rs`
Houses the vector-generation logic, embedded checked-in JSON, test-case schema, and validation tests. Important symbols are `TEST_VECTORS_JSON` via `include_str!`, `OUTPUT_LEN = 2 * BLOCK_LEN + 3` to catch partial-word bugs, `TEST_CASES`, `TEST_KEY`, `TEST_CONTEXT`, `paint_test_input`, `Cases`/`Case`, `generate_json`, and `parse_test_cases`. It depends on `blake3`, `reference_impl`, `serde`, `serde_json`, and `hex`, and integrates as both a golden-vector producer and a correctness harness spanning default hash, keyed hash, derive-key, incremental updates, and XOF output. Risks are implicit dependence on exact JSON formatting for the “up to date” test and broad reliance on `unwrap`; study notes: the chosen lengths deliberately stress block, chunk, subtree, and SIMD-bandwidth boundaries.

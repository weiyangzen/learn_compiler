# Research: sources/mold/third-party/blake3/test_vectors/src/bin/generate.rs

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/test_vectors/src/bin/generate.rs`
Tiny binary entrypoint that prints `test_vectors::generate_json()` including the trailing newline. Its only role is regenerating `test_vectors.json` deterministically from library logic. Dependency surface is minimal; the main study note is that output formatting policy lives in the library, not here.

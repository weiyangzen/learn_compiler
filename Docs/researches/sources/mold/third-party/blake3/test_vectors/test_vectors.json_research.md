# Research: sources/mold/third-party/blake3/test_vectors/test_vectors.json

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/test_vectors/test_vectors.json`
Checked-in golden data file containing metadata plus per-input-length outputs for `hash`, `keyed_hash`, and `derive_key`. Its schema mirrors `Cases`/`Case` in `src/lib.rs`, and outputs are hex-encoded extended outputs rather than just 32-byte digests. Integration role is as a portable, language-neutral oracle for regression testing and external implementation validation. Risk is purely drift: if hashing logic or case generation changes without regenerating this file, tests fail.

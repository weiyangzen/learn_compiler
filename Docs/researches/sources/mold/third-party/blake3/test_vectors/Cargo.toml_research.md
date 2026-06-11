# Research: sources/mold/third-party/blake3/test_vectors/Cargo.toml

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/test_vectors/Cargo.toml`
Defines a small crate for generating and validating BLAKE3 test vectors. Important config is the feature forwarding (`neon`, `prefer_intrinsics`, `pure`, `wasm32_simd`) into the parent `blake3` crate, plus path dependencies on `../` and `../reference_impl`. Its integration role is to exercise the main implementation against a reference implementation and to emit checked-in JSON vectors; the comment warns CI scripts depend on these exact path relationships. Risk is mostly build fragility: path changes break `cross_test.sh` and cross-target CI.

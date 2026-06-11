# Research: sources/mold/third-party/blake3/benches/bench.rs

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/benches/bench.rs`
- Purpose and role: nightly-only microbenchmark suite (`#![feature(test)]`) for compression primitives, SIMD backends, full hashing modes, XOF output, and reference-vs-optimized comparisons.
- Important symbols and dependencies: `RandomInput` randomizes both bytes and page offset to reduce cache/alignment artifacts; benchmarks call `blake3::platform::Platform` backends, `blake3::hash`, `blake3::Hasher`, `reference_impl::Hasher`, and optional `update_rayon`; many benches are cfg-gated for x86 SIMD, NEON, wasm SIMD, or `rayon`.
- Risks and study notes: these are performance probes, not correctness checks; unstable `test::Bencher` ties them to nightly Rust; `bench_two_updates` documents a specific parallelism-regression case and is useful for understanding the tree-splitting expectations in the core algorithm.

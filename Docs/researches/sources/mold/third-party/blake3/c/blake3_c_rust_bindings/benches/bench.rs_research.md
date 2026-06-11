# Research: sources/mold/third-party/blake3/c/blake3_c_rust_bindings/benches/bench.rs

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/benches/bench.rs`
- Purpose: benchmark harness comparing portable and SIMD-backed low-level C entry points plus high-level incremental hashing paths.
- Important symbols: `RandomInput` randomizes both bytes and starting page offset to reduce cache/alignment artifacts; `CompressInPlaceFn` and `HashManyFn` encode the FFI ABI under test.
- Coverage: benchmarks single-block compression, `hash_many` over chunk inputs and parent-node inputs, incremental `Hasher::update`, optional TBB update, and a special two-update benchmark guarding chunk-splitting behavior.
- Dependencies: relies on runtime detection helpers from `blake3_c_rust_bindings`, `arrayref`/`ArrayVec` for fixed-size input views, `page_size` for offset randomization, and unstable `test::Bencher`.
- Integration role: validates performance characteristics of the same symbols exported by the C code and assembly/intrinsic variants selected by the build.
- Risks/study notes: AVX-512 benches are not `cfg`-gated by architecture, only by runtime detection helpers exposed from the crate; benchmark results depend heavily on nightly toolchain behavior and host CPU features.

# Research: sources/mold/third-party/blake3/c/blake3_c_rust_bindings/Cargo.toml

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/Cargo.toml`
- Purpose: Rust crate manifest for test/benchmark bindings to the C BLAKE3 implementation, explicitly not intended for production use.
- Important configuration: `prefer_intrinsics` forces x86-64 builds away from assembly to C intrinsic implementations; `neon` enables NEON bindings without runtime detection; `tbb` enables multithreaded TBB-backed updates.
- Dependencies: build uses `cc` and `ignore`; tests/benches use `arrayref`, `arrayvec`, `page_size`, `rand`, `rand_chacha`, and a local `reference_impl`.
- Integration role: this crate sits on top of the C implementation, providing Rust FFI coverage plus benchmarking/test harnesses against the reference Rust implementation.
- Risks: `reference_impl = { path = "../../reference_impl" }` is intentionally relative to the repo layout, which is why `cross_test.sh` has to rewrite it; `#![feature(test)]` benches imply nightly Rust for benchmark runs.

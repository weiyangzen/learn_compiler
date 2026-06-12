# Research: sources/rust/library/portable-simd/.github/workflows/ci.yml

## Purpose
This workflow defines portable-simd's continuous integration matrix for formatting, linting, native tests, cross-target tests, wasm tests, documentation, and Miri. It is designed to catch API, codegen, target-feature, and architecture-specific SIMD regressions.

## Important APIs/Data Structures
The workflow runs on pull requests and pushes to `master`. Global environment values include `CARGO_NET_RETRY`, `RUSTUP_MAX_RETRIES`, and `PROPTEST_CASES`. Jobs include `rustfmt`, `clippy`, `x86-tests`, `macos-tests`, `wasm-tests`, `cross-tests`, and `miri`. Matrices enumerate many Rust targets and x86 target features such as default, native, SSE variants, AVX, and AVX2.

## Control Flow
Each job checks out the repository, installs the needed target or tool, configures `RUSTFLAGS` where relevant, then runs format, lint, test, doc, cross, wasm-pack, or Miri commands. x86 tests run debug and release cargo tests plus docs. Cross tests install `cross`, configure QEMU runners for some targets, and run debug and release tests. Miri shards tests across four partitions with `cargo miri nextest run`.

## Dependencies
The workflow depends on GitHub Actions runners, Rustup, Cargo, Clippy, rustfmt, rustdoc, wasm-pack, Firefox headless support, `cross`, QEMU user emulation, `cargo-nextest`, and target standard libraries.

## Integration Points
It directly validates the workspace rooted by `Cargo.toml`, including `crates/core_simd`. It also informs code paths with target-specific behavior, especially x86 feature handling, wasm SIMD, aarch64, powerpc, riscv, loongarch, and Miri-sensitive unsafe code.

## Risks
Large target matrices are prone to runner drift, unavailable target support, QEMU bugs, and feature-dependent false failures. Comments document known disabled targets and unstable areas, including MIPS, some powerpc64 QEMU behavior, and AVX-512 availability.

## Test/Build Signals
Primary signals are successful `cargo fmt --check`, `cargo clippy --all-targets`, `cargo test` in debug and release across matrix targets, `cargo doc` with `RUSTDOCFLAGS=-Dwarnings`, `wasm-pack test`, `cross test`, and sharded Miri nextest results.

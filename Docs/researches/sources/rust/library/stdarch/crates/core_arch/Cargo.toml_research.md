# Research: sources/rust/library/stdarch/crates/core_arch/Cargo.toml

## Purpose
This manifest defines the `core_arch` crate, Rust's architecture-specific intrinsic implementation crate for `core::arch`.

## Important APIs/Data Structures
- Package metadata: `core_arch` version `0.1.5`, edition 2024, no-std/hardware-support categories, experimental maintenance status.
- Dev dependency: `stdarch-test` via path `../stdarch-test`.
- Target-specific dev dependency: `syscalls` for `cfg(all(target_arch = "x86_64", target_os = "linux"))`.
- Clippy lint allowances: `too_long_first_doc_paragraph`, `missing_transmute_annotations`, and `useless_transmute`.

## Control Flow
There is no runtime flow. Cargo uses this manifest to compile the intrinsic crate and pull in test-only helpers.

## Dependencies
The crate's tests depend on `stdarch-test`; Linux x86_64 tests additionally use `syscalls`. The manifest depends on workspace package resolution and metadata from the root workspace.

## Integration Points
CI scripts build, test, and document this manifest directly. Architecture modules such as `src/aarch64/mod.rs` and `src/aarch64/mte.rs` are part of this crate. The `assert-instr-macro` path is reached through test helper dependencies.

## Risks
Dev dependencies can accidentally become unavailable for no-std or cross-target test configurations. Lint allowances are narrow; new clippy warnings outside the allowed set can break future stricter checks if clippy is re-enabled.

## Test/Build Signals
`ci/run.sh` runs cargo test/build against this manifest for every target/profile. `ci/dox.sh` builds and documents it across documentation targets. The workflow's Miri job also targets package `core_arch`.

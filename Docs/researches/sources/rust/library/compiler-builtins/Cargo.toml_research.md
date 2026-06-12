# Research: sources/rust/library/compiler-builtins/Cargo.toml

## Purpose

This is the root workspace manifest for the standalone `compiler-builtins` repository. It defines workspace membership, shared dependency versions, excluded crates, and build profiles used by tests, benches, and CI.

## Important APIs/Data Structures

The manifest uses workspace resolver `2`, lists members such as `builtins-shim`, `builtins-test`, libm crates, utility crates, and test crates, and excludes `builtins-test-intrinsics` and the real `compiler-builtins` crate for specialized reasons. `[workspace.dependencies]` centralizes versions and path dependencies. Custom profiles include panic-abort `dev` and `release`, `release-checked`, `release-opt`, and benchmark settings required by gungraun.

## Control Flow

Cargo uses this file to select default members, resolve features and dependency versions, and apply profile settings during build/test/bench invocations. Exclusion comments explain that `builtins-test-intrinsics` needs opposite features and that `builtins-shim` is used to test out of tree without the rustc `core` path dependency.

## Dependencies

Shared dependencies cover compiler-builtins testing and libm validation: `cc`, `criterion`, `gungraun`, `gmp-mpfr-sys`, `libtest-mimic`, `object`, `rand*`, `rug`, `rustc_apfloat`, `syn`, `quote`, and internal path crates. The manifest depends on the workspace directory layout matching the member paths.

## Integration Points

This file is the anchor for GitHub CI, local Cargo commands, release automation, benchmarking, and the shim crate. The panic-abort profile settings are important because compiler runtime code is often validated in no-std or runtime-like environments.

## Risks

Changing workspace membership or default members can silently skip important tests or include crates that require incompatible feature sets. Shared dependency upgrades can affect benchmark baselines and platform support. Profile changes can invalidate assumptions about unwinding, no-panic checks, or instruction-count benchmarks.

## Test/Build Signals

Signals include `cargo test --workspace`, `cargo clippy --workspace --all-targets`, `cargo fmt`, benchmark feature builds, and CI matrix builds. A resolver or membership mistake usually surfaces as build failures, missing package errors, or unexpected feature unification.

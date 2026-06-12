# Research: sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/Cargo.lock

## Purpose

`sources/rust/tests/run-make-cargo/sanitizer-cfi-build-std-clang/Cargo.lock` pins Cargo dependency resolution for the adjacent run-make-cargo test crate.

## Important APIs and Data Structures

The lockfile format version is `4`. Package entries include `cfi-types`, `cross-lang-cfi-types-crate-abort`, `cross-lang-cfi-types-crate-not-abort`, `indirect-arity-mismatch-abort`, `indirect-pointee-type-mismatch-abort`, `indirect-return-type-mismatch-abort`, `indirect-type-mismatch-abort`, `indirect-type-qualifier-mismatch-abort`, `invalid-branch-target-abort`.

## Control Flow

There is no executable control flow. Cargo loads this file after the manifest, verifies checksums and package versions, and uses the pinned graph for locked builds in the test scenario.

## Dependencies

It depends on Cargo lockfile semantics, crates.io or local package metadata referenced by the adjacent manifest, and the compiler toolchain used by compiletest.

## Integration Points

The lockfile integrates with the neighboring Cargo manifest and `rmake.rs` recipe so the test covers compiler behavior rather than dependency resolver drift.

## Risks

The main risk is stale lock metadata after manifest edits or unrelated churn from regenerating with a different Cargo version or feature set.

## Test and Build Signals

Useful signals are successful `cargo metadata --locked`, the run-make-cargo recipe passing, and absence of Cargo stale-lockfile diagnostics.

# Research: sources/rust/library/stdarch/crates/stdarch-verify/build.rs

## Purpose

This build script tells Cargo when to rerun `stdarch-verify` builds based on changes to architecture intrinsic source files.

## Important APIs/Data Structures

The script uses `Path` traversal rooted at the parent of `CARGO_MANIFEST_DIR`. `main()` selects architecture roots, and `walk(root)` recursively emits `cargo:rerun-if-changed=<path>` for `.rs` files.

## Control Flow

`main()` computes the stdarch crate root, logs it, and walks `core_arch/src/x86`, `core_arch/src/x86_64`, `core_arch/src/arm`, and `core_arch/src/aarch64`. `walk()` recurses into directories, ignores non-Rust files, and prints one Cargo directive for each Rust file.

## Dependencies

Only the Rust standard library is used. The script depends on the expected relative workspace layout where `stdarch-verify` is a sibling of `core_arch`.

## Integration Points

The emitted Cargo directives support proc macro tests that parse `core_arch` source files. Without these rerun directives, edits in source files outside the `stdarch-verify` crate might not trigger rebuilds of generated verification metadata.

## Risks

The directory list is hard-coded and omits `arm_shared/neon`, even though the proc macro's `arm_functions` includes that directory. If Cargo does not otherwise notice changes there, verification rebuilds may be stale. The script unwraps directory reads and file metadata, so missing directories or layout changes fail the build script immediately.

## Test/Build Signals

Cargo build output should include rerun tracking for each discovered `.rs` file. If verification tests do not update after editing an architecture source, this script's hard-coded walk roots are a likely cause.

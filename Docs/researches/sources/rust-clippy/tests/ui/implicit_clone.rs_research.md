# Research: sources/rust-clippy/tests/ui/implicit_clone.rs

## Purpose
This UI test exercises `clippy::implicit_clone`, `clippy::clone_on_copy`, `clippy::redundant_clone`, `clippy::ptr_arg` coverage for implicit clone scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::implicit_clone, clippy::clone_on_copy, clippy::redundant_clone, clippy::ptr_arg
- Functions: return_owned_from_slice, own_same, own_same_from_ref, own_different, to_vec, borrow, to_owned, main
- Structs: Kitten, BorrowedKitten, NoClone
- Impl blocks: Kitten, Borrow<BorrowedKitten> for Kitten, ToOwned for BorrowedKitten, ToOwned for NoClone
- API families used: collection APIs, numeric casts/arithmetic, path/io APIs

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::implicit_clone)]; #![allow(clippy::clone_on_copy, clippy::redundant_clone)]
- Imports: std::borrow::Borrow; std::ffi::{OsStr, OsString}; std::path::PathBuf

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::implicit_clone, clippy::clone_on_copy, clippy::redundant_clone, clippy::ptr_arg, allowing the harness to run the focused scenario without external setup.
- Module declarations such as weird define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 144 lines, 3283 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::implicit_clone)]; #![allow(clippy::clone_on_copy, clippy::redundant_clone)].
- Inline comments mark expected behavior, including: we expect no lint for this; we expect no lints for this; this shouldn't lint; issue #8227.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.

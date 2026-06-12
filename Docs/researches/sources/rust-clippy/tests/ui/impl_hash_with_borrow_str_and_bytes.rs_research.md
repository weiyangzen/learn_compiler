# Research: sources/rust-clippy/tests/ui/impl_hash_with_borrow_str_and_bytes.rs

## Purpose
This UI test exercises `clippy::impl_hash_borrow_with_str_and_bytes` coverage for impl hash with borrow str and bytes scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::impl_hash_borrow_with_str_and_bytes
- Functions: hash, borrow
- Structs: ExampleType, ShouldNotRaiseForHash, ShouldNotRaiseForBorrow, ShouldNotRaiseForHashBorrowStr, ShouldNotRaiseForHashBorrowSlice, Derived, GenericExampleType, GenericExampleType2
- Impl blocks: Hash for ExampleType, Borrow<str> for ExampleType, Borrow<[u8]> for ExampleType, Hash for ShouldNotRaiseForHash, Borrow<str> for ShouldNotRaiseForBorrow, Borrow<[u8]> for ShouldNotRaiseForBorrow, Hash for ShouldNotRaiseForHashBorrowStr, Borrow<str> for ShouldNotRaiseForHashBorrowStr
- API families used: numeric casts/arithmetic

## Control Flow
- The file is organized around hash, borrow, each acting as a compile-time fixture rather than a runtime unit test.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::impl_hash_borrow_with_str_and_bytes)]
- Imports: std::borrow::Borrow; std::hash::{Hash, Hasher}

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::impl_hash_borrow_with_str_and_bytes, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 136 lines, 2636 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::impl_hash_borrow_with_str_and_bytes)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.

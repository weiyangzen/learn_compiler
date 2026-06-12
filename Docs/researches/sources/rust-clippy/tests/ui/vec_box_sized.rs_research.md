# Research: sources/rust-clippy/tests/ui/vec_box_sized.rs

## Purpose
Tests detection of `Vec<Box<T>>` for sized, small types where boxing inside a vector is usually unnecessary, while accepting unsized, large, allocator-mismatched, and trait-object cases.

## Important APIs/Data Structures
Primary lint: `clippy::vec_box`. Uses `Vec`, `Box`, custom `Allocator`, `DummyAllocator`, `SizedStruct`, `UnsizedStruct`, `BigStruct`, and nested modules.

## Control Flow
`should_trigger` contains consts, statics, fields, tuple structs, nested vectors, and allocator-matching return types that should lint. `should_not_trigger` and closures provide accepted controls.

## Dependencies
Requires nightly `allocator_api` and `std::alloc` traits.

## Integration Points
Checks type-size reasoning, allocator parameter matching, nested type traversal, and module path resolution.

## Risks
Incorrect linting can penalize unsized data, intentionally heap-stored large values, or custom allocator combinations.

## Test/Build Signals
Marked `//@no-rustfix`; UI testing verifies diagnostics without automated edits.

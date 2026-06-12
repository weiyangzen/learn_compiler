# Research: sources/rust-clippy/tests/ui/verbose_file_reads.rs

## Purpose
Verifies that manually opening a `File` and calling `read_to_end` or `read_to_string` is linted in favor of concise filesystem helpers.

## Important APIs/Data Structures
Primary lint: `clippy::verbose_file_reads`. Uses `std::fs::File`, `std::io::Read`, buffers, and a local `Struct` with same-named methods as a false-positive guard.

## Control Flow
`main` first calls local methods that must not lint, then performs `File::open` followed by reads that should trigger diagnostics.

## Dependencies
Depends on `std::fs`, `std::io::Read`, and method resolution distinguishing real `File` from user types.

## Integration Points
Tests lint recognition of common file-reading idioms in result-returning functions.

## Risks
Name-based matching could flag unrelated APIs or miss reads through `File` aliases.

## Test/Build Signals
Expected diagnostics are annotated beside `f.read_to_end` and `f.read_to_string`.

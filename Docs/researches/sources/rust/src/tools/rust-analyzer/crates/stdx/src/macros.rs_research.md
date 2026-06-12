# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/macros.rs

## Purpose
This file defines small exported macros for formatted string accumulation and enum conversion boilerplate.

## Important APIs and Data Structures
`format_to!` appends `format_args!` output into an existing buffer. `format_to_acc!` appends and returns the buffer, useful in iterator folds. `impl_from!` generates `From` implementations for enum variants, including nested variant forms.

## Control Flow
The formatting macros bring `std::fmt::Write` into scope and ignore the formatting result. `impl_from!` expands into direct enum constructors for every listed variant or generic variant.

## Dependencies
They depend only on standard formatting traits and macro expansion.

## Integration Points
`main.rs` slow tests use `format_to_acc` to build fixture strings. Many rust-analyzer crates can use `impl_from!` to reduce repetitive conversion impls.

## Risks
Formatting errors are discarded; this is acceptable for `String` but would hide errors for unusual buffers. Macro patterns are specialized and may need extension for more complex enum shapes.

## Test/Build Signals
Build failures in downstream macro users are the main signal. Simple compile tests or examples can validate new macro pattern support.

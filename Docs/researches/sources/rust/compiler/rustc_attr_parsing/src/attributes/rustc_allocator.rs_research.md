# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/rustc_allocator.rs

## Purpose
Parses internal allocator function markers.

## Important APIs/data structures
No-args parsers create `RustcAllocator`, `RustcAllocatorZeroed`, `RustcDeallocator`, and `RustcReallocator`. `RustcAllocatorZeroedVariantParser` accepts a name-value string and creates `RustcAllocatorZeroedVariant { name }`.

## Control flow
No-args markers are handled by the shared adapter. The zeroed-variant parser requires `#[rustc_allocator_zeroed_variant = "..."]`-style name-value string form.

## Dependencies
Uses the common parser prelude and target policies allowing normal and foreign functions.

## Integration points
Allocator lowering and allocation shim logic consume these markers on functions.

## Risks
The parser validates only syntactic form and target category; relationships among allocator functions are checked elsewhere.

## Test/build signals
Cover each allocator marker, foreign-function placement, argument rejection for no-args markers, missing/non-string zeroed variant names, and duplicate handling.

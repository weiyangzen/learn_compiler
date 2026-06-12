# Research: sources/rust/tests/ui/layout/ice-non-last-unsized-field-issue-121473.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: Regression test for #121473 Checks that no ICE occurs when `size_of` is applied to a struct that has an unsized It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `BadStruct`, enum `BadEnum1`, enum `BadEnum2`, enum `BadEnumMultiVariant`, union `BadUnion`, struct `StructWithProjections`, fn `main`.

Key declared items:
- `struct BadStruct`
- `enum BadEnum1`
- `enum BadEnum2`
- `enum BadEnumMultiVariant`
- `union BadUnion`
- `struct StructWithProjections`
- `fn main`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 6 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::mem::size_of`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 6 total; samples: `~^ ERROR the size for values of type `str` cannot be known at compilation time`; `~^ ERROR the size for values of type `str` cannot be known at compilation time`; `~^ ERROR the size for values of type `str` cannot be known at compilation time`; `~^ ERROR the size for values of type `str` cannot be known at compilation time`; `~^ ERROR the size for values of type `str` cannot be known at compilation time`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

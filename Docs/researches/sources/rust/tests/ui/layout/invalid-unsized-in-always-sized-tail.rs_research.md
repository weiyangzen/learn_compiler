# Research: sources/rust/tests/ui/layout/invalid-unsized-in-always-sized-tail.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: issue: rust-lang/rust#126939 ! This used to ICE, because the layout algorithm did not check for unsized types ! in the struct tail of always-sized types (i.e. those that cannot be unsized) It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `MySlice`, type `MySliceBool`, struct `P2`, static `CHECK`, fn `main`.

Key declared items:
- `struct MySlice`
- `type MySliceBool`
- `struct P2`
- `static CHECK`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `align_of`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR: the size for values of type `[bool]` cannot be known at compilation time`; `~? ERROR the type `MySlice<[bool]>` has an unknown layout`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

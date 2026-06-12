# Research: sources/rust/tests/ui/layout/layout-type-err-nested-structs-114435.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct, impl, fn `new`, impl `std`, type `Target`, fn `deref`, struct `Bottom`, impl `Bottom`, fn `new`, fn `main`. Macro definitions or invocations are part of the public test surface for expansion or parsing.

Key declared items:
- `struct`
- `impl`
- `fn new`
- `impl std`
- `type Target`
- `fn deref`
- `struct Bottom`
- `impl Bottom`
- `fn new`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~ ERROR reached the recursion limit finding the struct tail for `Bottom``. The file uses Rust UI annotation comments, so span placement is part of the build signal.

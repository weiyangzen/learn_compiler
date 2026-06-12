# Research: sources/rust/tests/ui/layout/rust-call-abi-not-a-tuple-ice-81974.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ICE argument to function with "rust-call" ABI is not a tuple issue: rust-lang/rust#81974 It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `CachedFun`, impl, fn `new`, impl, type `Output`, fn `call_once`, impl, fn `call_mut`, fn `main`. Relevant crate/item attributes include `feature(unboxed_closures)`, `feature(fn_traits)`.

Key declared items:
- `struct CachedFun`
- `impl`
- `fn new`
- `impl`
- `type Output`
- `fn call_once`
- `impl`
- `fn call_mut`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 8 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::collections::HashMap`
- `use std::hash::Hash`
- `feature unboxed_closures`
- `feature fn_traits`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 8 total; samples: `~^ ERROR type parameter to bare `FnOnce` trait must be a tuple`; `~^ ERROR functions with the "rust-call" ABI must take a single non-self tuple argument`; `~| ERROR type parameter to bare `FnOnce` trait must be a tuple`; `~^ ERROR `A` is not a tuple`; `~^ ERROR type parameter to bare `FnMut` trait must be a tuple`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

# Research: sources/rust/tests/ui/layout/unknown-when-ptr-metadata-is-DST.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ~| NOTE evaluation of `return_str::{constant#0}` failed here It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `return_str`, fn `main`. Relevant crate/item attributes include `feature(ptr_metadata)`, `feature(trivial_bounds)`.

Key declared items:
- `fn return_str`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature ptr_metadata`
- `feature trivial_bounds`
- `std::ptr`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR entering unreachable code`; `~| NOTE evaluation of `return_str::{constant#0}` failed here`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

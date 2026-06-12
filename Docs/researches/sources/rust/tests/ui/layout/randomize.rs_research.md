# Research: sources/rust/tests/ui/layout/randomize.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: these types only have their field offsets taken, they're never constructed

## Important APIs/Data Structures
Top-level declarations include struct `Foo`, struct `Wrapper`, struct `TransparentWrapper`, const `_`, struct `Unsizable`, fn `main`. Representation attributes present: `repr(transparent)`. Relevant crate/item attributes include `feature(offset_of_enum)`, `allow(dead_code)`, `allow(dead_code)`, `repr(transparent)`, `allow(dead_code)`, `cfg(not(randomize_layout))`, `cfg(randomize_layout)`, `cfg(randomize_layout)`.

Key declared items:
- `struct Foo`
- `struct Wrapper`
- `struct TransparentWrapper`
- `const _`
- `struct Unsizable`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `use std::ptr`
- `feature offset_of_enum`
- `std::mem`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

# Research: sources/rust/tests/ui/layout/trivial-bounds-sized.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ! With trivial bounds, it is possible to have ADTs with unsized fields ! in arbitrary places. Test that we do not ICE for such types.

## Important APIs/Data Structures
Top-level declarations include struct `Struct`, union `Union`, enum `Enum`, enum `Check`, fn `main`. Relevant crate/item attributes include `feature(trivial_bounds)`.

Key declared items:
- `struct Struct`
- `union Union`
- `enum Enum`
- `enum Check`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `feature trivial_bounds`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

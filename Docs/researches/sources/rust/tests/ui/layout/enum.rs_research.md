# Research: sources/rust/tests/ui/layout/enum.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ! Various enum layout tests.

## Important APIs/Data Structures
Top-level declarations include enum `UninhabitedVariantAlign`, enum `UninhabitedVariantSpace`, enum `ScalarPairDifferingSign`, enum `Never`, enum `DefinedLayoutAllUninhabited`. Representation attributes present: `repr(u32)`. Relevant crate/item attributes include `feature(rustc_attrs)`, `feature(never_type)`, `crate_type = "lib"`, `rustc_dump_layout(backend_repr)`, `repr(u32)`.

Key declared items:
- `enum UninhabitedVariantAlign`
- `enum UninhabitedVariantSpace`
- `enum ScalarPairDifferingSign`
- `enum Never`
- `enum DefinedLayoutAllUninhabited`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `feature rustc_attrs`
- `feature never_type`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

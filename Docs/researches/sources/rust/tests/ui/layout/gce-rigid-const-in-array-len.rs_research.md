# Research: sources/rust/tests/ui/layout/gce-rigid-const-in-array-len.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ! With `feature(generic_const_exprs)`, anon consts (e.g. length in array types) will ! inherit their parent's predicates. When combined with `feature(trivial_bounds)`, it ! is possible to have an unevaluated constant tha

## Important APIs/Data Structures
Top-level declarations include trait `A`, const `B`, struct `S`. Relevant crate/item attributes include `feature(rustc_attrs)`, `feature(generic_const_exprs)`, `feature(trivial_bounds)`, `crate_type = "lib"`.

Key declared items:
- `trait A`
- `const B`
- `struct S`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `feature rustc_attrs`
- `feature generic_const_exprs`
- `feature trivial_bounds`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

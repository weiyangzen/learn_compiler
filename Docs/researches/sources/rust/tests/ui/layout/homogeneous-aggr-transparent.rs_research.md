# Research: sources/rust/tests/ui/layout/homogeneous-aggr-transparent.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: Regression test for #115664. We want to ensure that `repr(transparent)` wrappers do not affect the result of `homogeneous_aggregate`. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include type `Tuple`, struct `Zst`, struct `Wrapper1`, struct `Wrapper2`, struct `Wrapper3`, union `WrapperUnion`, type `Test0`, type `Test1`, type `Test2`, type `Test3`, type `Test4`, fn `main`. Representation attributes present: `repr(transparent)`, `repr(transparent)`, `repr(transparent)`, `repr(transparent)`. Relevant crate/item attributes include `feature(rustc_attrs)`, `feature(transparent_unions)`, `repr(transparent)`, `repr(transparent)`, `repr(transparent)`, `repr(transparent)`.

Key declared items:
- `type Tuple`
- `struct Zst`
- `struct Wrapper1`
- `struct Wrapper2`
- `struct Wrapper3`
- `union WrapperUnion`
- `type Test0`
- `type Test1`
- `type Test2`
- `type Test3`
- `type Test4`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 5 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use std::marker::PhantomData`
- `feature rustc_attrs`
- `feature transparent_unions`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 5 total; samples: `~^ ERROR homogeneous_aggregate: Ok(Homogeneous(Reg { kind: Float, size: Size(4 bytes) }))`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous(Reg { kind: Float, size: Size(4 bytes) }))`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous(Reg { kind: Float, size: Size(4 bytes) }))`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous(Reg { kind: Float, size: Size(4 bytes) }))`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous(Reg { kind: Float, size: Size(4 bytes) }))`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

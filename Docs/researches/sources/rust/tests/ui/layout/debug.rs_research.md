# Research: sources/rust/tests/ui/layout/debug.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include enum `E`, struct `S`, union `U`, type `Test`, type `T`, fn `f`, union `V`, union `W`, union `Y`, union `P1`, union `P2`, struct `F32x4`, union `P3`, union `P4`, plus 10 more. Representation attributes present: `repr(packed(1))`, `repr(packed(1))`, `repr(simd)`, `repr(packed(1))`, `repr(packed(1))`, `repr(packed(1))`. Relevant crate/item attributes include `feature(never_type, rustc_attrs, type_alias_impl_trait, repr_simd)`, `crate_type = "lib"`, `repr(packed(1))`, `repr(packed(1))`, `repr(simd)`, `repr(packed(1))`, `repr(packed(1))`, `repr(packed(1))`.

Key declared items:
- `enum E`
- `struct S`
- `union U`
- `type Test`
- `type T`
- `fn f`
- `union V`
- `union W`
- `union Y`
- `union P1`
- `union P2`
- `struct F32x4`
- ... plus 12 more.

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature never_type`
- `feature rustc_attrs`
- `feature type_alias_impl_trait`
- `feature repr_simd`
- `std::mem`
- `MaybeUninit`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~^ ERROR: unions cannot have zero fields`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

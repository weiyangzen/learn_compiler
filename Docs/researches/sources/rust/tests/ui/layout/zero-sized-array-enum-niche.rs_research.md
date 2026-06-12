# Research: sources/rust/tests/ui/layout/zero-sized-array-enum-niche.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: Various tests around the behavior of zero-sized arrays and enum niches, especially that they have coherent size and alignment. The original problem in #99836 came from ndarray's `TryFrom` for

## Important APIs/Data Structures
Top-level declarations include type `AlignedResult`, enum `MultipleAlignments`, struct `Packed`, type `NicheLosesToTagged`, enum `U16IsZero`, type `NicheWinsOverTagged`. Representation attributes present: `repr(u16)`, `repr(packed)`, `repr(u16)`. Relevant crate/item attributes include `crate_type = "lib"`, `feature(rustc_attrs)`, `repr(packed)`, `repr(u16)`.

Key declared items:
- `type AlignedResult`
- `enum MultipleAlignments`
- `struct Packed`
- `type NicheLosesToTagged`
- `enum U16IsZero`
- `type NicheWinsOverTagged`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `feature rustc_attrs`
- `NonZero`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

# Research: sources/rust/tests/ui/layout/unconstrained-param-ice-137308.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ! Regression test for <https://github.com/rust-lang/rust/issues/137308>. ! ! This used to ICE in layout computation, because `<u8 as A>::B` fails to normalize It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include trait `A`, const `B`, impl, const `B`, struct `S`. Relevant crate/item attributes include `feature(rustc_attrs)`, `crate_type = "lib"`.

Key declared items:
- `trait A`
- `const B`
- `impl`
- `const B`
- `struct S`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature rustc_attrs`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `~^ ERROR: the type has an unknown layout`; `~| ERROR: type annotations needed`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

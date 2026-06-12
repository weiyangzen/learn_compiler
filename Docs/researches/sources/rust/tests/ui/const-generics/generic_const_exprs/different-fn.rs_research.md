# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/different-fn.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: struct Foo<T>(PhantomData<T>);`
- `line 9: fn test<T>() -> [u8; size_of::<T>()] {`
- `line 15: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[u8; size_of::<T>()]`; `[0; size_of::<Foo<T>>()]`
- const generic arguments: `::<T>`; `::<Foo<T>`; `::<u32>`
- associated constants: `::P`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 11: ^ ERROR unconstrained generic constant`
- `line 12: | ERROR mismatched types`

## Dependencies
Source-level dependencies and harness links:
- `use std::mem::size_of`
- `use std::marker::PhantomData`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 17 lines; expected diagnostic markers: 2; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

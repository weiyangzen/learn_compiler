# Research: sources/rust/tests/ui/const-generics/mgca/adt_expr_arg_tuple_expr_fail.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: trait Trait {`
- `line 6: type const ASSOC: usize;`
- `line 9: fn takes_tuple<const A: (u32, u32)>() {}`
- `line 10: fn takes_nested_tuple<const A: (u32, (u32, u32))>() {}`
- `line 12: fn generic_caller<T: Trait, const N: usize, const N2: u32>() {`
- `line 26: fn main() {}`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`, `unsized_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const A: (u32, u32)>`; `<const A: (u32, (u32, u32))>`; `<T: Trait, const N: usize, const N2: u32>`; `::<{ (N, N2) }>`; `::<{ (N, T::ASSOC) }>`
- associated constants: `::ASSOC`; `<T as Trait>::ASSOC`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 14: ^ ERROR the constant `N` is not of type `u32``
- `line 16: ^ ERROR the constant `N` is not of type `u32``
- `line 17: | ERROR the constant `<T as Trait>::ASSOC` is not of type `u32``
- `line 20: ^ ERROR the constant `N` is not of type `u32``
- `line 22: ^ ERROR the constant `N` is not of type `u32``
- `line 23: | ERROR the constant `<T as Trait>::ASSOC` is not of type `u32``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 26 lines; expected diagnostic markers: 6; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

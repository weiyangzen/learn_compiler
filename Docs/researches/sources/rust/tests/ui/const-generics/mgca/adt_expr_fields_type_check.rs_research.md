# Research: sources/rust/tests/ui/const-generics/mgca/adt_expr_fields_type_check.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: struct S1<T> {`
- `line 11: struct S2<T>(T, isize);`
- `line 14: enum En<T> {`
- `line 19: fn accepts_1<const N: S1<u8>>() {}`
- `line 20: fn accepts_2<const N: S2<u8>>() {}`
- `line 21: fn accepts_3<const N: En<u8>>() {}`
- `line 23: fn bar<const N: bool>() {`
- `line 38: fn main() {}`
Compiler feature gates used: `adt_const_params`, `min_generic_const_args`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: S1<u8>`; `<const N: S2<u8>`; `<const N: En<u8>`; `<const N: bool>`; `::<{ S1::<u8>`
- associated constants: `::C`; `::V`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 25: ^ ERROR the constant `N` is not of type `u8``
- `line 26: | ERROR the constant `N` is not of type `isize``
- `line 28: ^ ERROR the constant `N` is not of type `u8``
- `line 29: | ERROR the constant `N` is not of type `isize``
- `line 31: ^ ERROR the constant `N` is not of type `u8``
- `line 33: ^ ERROR the constant `N` is not of type `i64``
- `line 35: ^ ERROR mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 38 lines; expected diagnostic markers: 7; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/error_in_ty.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ compile-flags: -Znext-solver=coherence

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: pub struct A<const z: [usize; x]> {}`
- `line 10: impl A<2> {`
- `line 12: pub const fn B() {}`
- `line 16: impl A<2> {`
- `line 18: pub const fn B() {}`
- `line 21: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[usize; x]`
- const generic arguments: `<const z: [usize; x]>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 7: ^ ERROR: cannot find value `x` in this scope`
- `line 8: | ERROR: `[usize; x]` is forbidden as the type of a const generic parameter`
- `line 11: ^ ERROR: mismatched types`
- `line 13: ^ ERROR: duplicate definitions`
- `line 17: ^ ERROR: mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 21 lines; expected diagnostic markers: 5; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

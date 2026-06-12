# Research: sources/rust/tests/ui/const-generics/occurs-check/unused-substs-2.rs

## Purpose
This Rust UI test exercises occurs-check behavior while unifying consts. The file is scoped to `sources/rust/tests/ui/const-generics/occurs-check` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: struct Foo<const N: usize>;`
- `line 10: trait Bind<T> {`
- `line 11: fn bind() -> (T, Self);`
- `line 15: impl<T> Bind<T> for Foo<{ 6 + 1 }> {`
- `line 16: fn bind() -> (T, Self) {`
- `line 21: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: usize>`; `<{ 6 + 1 }>`
- associated constants: `::I`; `::U`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 23: ^ ERROR mismatched types`
- `line 24: | NOTE cyclic type`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 29 lines; expected diagnostic markers: 2; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

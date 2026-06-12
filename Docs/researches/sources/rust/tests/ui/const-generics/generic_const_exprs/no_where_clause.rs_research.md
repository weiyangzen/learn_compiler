# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/no_where_clause.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: const fn complex_maths(n : usize) -> usize {`
- `line 8: pub struct Example<const N: usize> {`
- `line 14: impl<const N: usize> Example<N> {`
- `line 15: pub fn new() -> Self {`
- `line 25: impl Example<2> {`
- `line 26: pub fn sum(&self) -> f32 {`
- `line 31: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[f32; N]`; `[f32; complex_maths(N)]`; `[0.; N]`; `[0.; complex_maths(N)]`
- const generic arguments: `<const N: usize>`; `::<f32>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 11: ^ ERROR unconstrained generic`
- `line 19: ^ ERROR: unconstrained generic constant`
- `line 20: | ERROR: unconstrained generic constant`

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
- Source size: 31 lines; expected diagnostic markers: 3; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

# Research: sources/rust/tests/ui/const-generics/mgca/type_const-mismatched-type-incremental.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ incremental

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: type const R: usize = 1_i32; //~ ERROR: the constant `1` is not of type `usize``
- `line 6: type const U: usize = -1_i32; //~ ERROR: the constant `-1` is not of type `usize``
- `line 7: type const S: bool = 1i32; //~ ERROR: the constant `1` is not of type `bool``
- `line 8: type const T: bool = -1i32; //~ ERROR: the constant `-1` is not of type `bool``
- `line 10: fn main() {`
Compiler feature gates used: `min_generic_const_args`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 5: ERROR: the constant `1` is not of type `usize``
- `line 6: ERROR: the constant `-1` is not of type `usize``
- `line 7: ERROR: the constant `1` is not of type `bool``
- `line 8: ERROR: the constant `-1` is not of type `bool``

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
- Source size: 15 lines; expected diagnostic markers: 4; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

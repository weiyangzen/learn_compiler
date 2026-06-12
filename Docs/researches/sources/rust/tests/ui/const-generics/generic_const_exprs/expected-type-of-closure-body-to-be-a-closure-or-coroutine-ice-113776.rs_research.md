# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/expected-type-of-closure-body-to-be-a-closure-or-coroutine-ice-113776.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ edition: 2021

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: fn f<T>(`
- `line 22: pub fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- associated constants: `::S`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ ERROR cannot find type `F` in this scope`
- `line 17: ^ ERROR expected a type, found a trait`
- `line 18: | ERROR expected a type, found a trait`
- `line 19: | ERROR `()` is not an iterator`

## Dependencies
Source-level dependencies and harness links:
- `use core::ops::SubAssign`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 22 lines; expected diagnostic markers: 4; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

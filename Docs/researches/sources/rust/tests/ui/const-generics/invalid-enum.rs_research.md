# Research: sources/rust/tests/ui/const-generics/invalid-enum.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ edition:2015

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: enum CompileFlag {`
- `line 13: pub fn test_1<const CF: CompileFlag>() {}`
- `line 14: pub fn test_2<T, const CF: CompileFlag>(x: T) {}`
- `line 15: pub struct Example<const CF: CompileFlag, T = u32> {`
- `line 19: impl<const CF: CompileFlag, T> Example<CF, T> {`
- `line 20: const ASSOC_FLAG: CompileFlag = CompileFlag::A;`
- `line 23: pub fn main() {`
Compiler feature gates used: `adt_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const CF: CompileFlag>`; `<T, const CF: CompileFlag>`; `<const CF: CompileFlag, T = u32>`; `<const CF: CompileFlag, T>`; `::<CompileFlag::A>`
- associated constants: `::C`; `::A`; `::ASSOC_FLAG`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 25: ^ ERROR: expected type, found variant`
- `line 26: | ERROR: unresolved item provided when a constant was expected`
- `line 29: ^ ERROR: expected type, found variant`
- `line 30: | ERROR: unresolved item provided when a constant was expected`
- `line 33: ^ ERROR: expected type, found variant`
- `line 34: | ERROR: unresolved item provided when a constant was expected`
- `line 37: ^ ERROR: type provided when a constant was expected`

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 38 lines; expected diagnostic markers: 7; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

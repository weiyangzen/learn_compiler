# Research: sources/rust/tests/ui/const-generics/min_adt_const_params/min_adt_const_params-gate-fail.rs

## Purpose
This Rust UI test exercises minimal ADT const parameters and ConstParamTy gating. The file is scoped to `sources/rust/tests/ui/const-generics/min_adt_const_params` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 10: pub struct Meowl {`
- `line 16: pub struct Meowl2 {`
- `line 27: impl ConstParamTy_ for Meowl {}`
- `line 29: impl ConstParamTy_ for Meowl2 {}`
- `line 30: impl ConstParamTy_ for Meowl3 {}`
- `line 32: fn something<const N: Meowl2>() {}`
- `line 33: fn something2<const N: Meowl3>() {}`
- `line 35: fn main() {}`
Compiler feature gates used: `const_param_ty_trait`, `min_adt_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: Meowl2>`; `<const N: Meowl3>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 28: ^ ERROR the trait `ConstParamTy` may not be implemented for this struct`

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy_`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 35 lines; expected diagnostic markers: 1; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

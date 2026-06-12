# Research: sources/rust/tests/ui/const-generics/generic_const_parameter_types/lifetime_dependent_const_param.rs

## Purpose
This Rust UI test exercises generic const parameters with non-scalar or inferred parameter types. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_parameter_types` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: fn foo<'a, const N: &'a u32>() {}`
- `line 6: fn bar() {`
- `line 13: fn borrowck<'a, const N: &'static u32, const M: &'a u32>() {`
- `line 20: fn main() {}`
Compiler feature gates used: `adt_const_params`, `generic_const_parameter_types`, `unsized_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<'a, const N: &'a u32>`; `::<'static, { &1_u32 }>`; `::<'_, { &1_u32 }>`; `<'a, const N: &'static u32, const M: &'a u32>`; `::<'a, M>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 8: ^ ERROR: anonymous constants with lifetimes in their type are not yet supported`
- `line 10: ^ ERROR: anonymous constants with lifetimes in their type are not yet supported`
- `line 16: ^ ERROR: lifetime may not live long enough`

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
- Source size: 20 lines; expected diagnostic markers: 3; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

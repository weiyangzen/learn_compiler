# Research: sources/rust/tests/ui/const-generics/generic_const_parameter_types/evaluate_const_parameter_in_mir.rs

## Purpose
This Rust UI test exercises generic const parameters with non-scalar or inferred parameter types. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_parameter_types` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: fn foo<T: ConstParamTy_, const N: usize, const M: [T; N]>() -> [T; N] {`
- `line 12: fn main() {`
Compiler feature gates used: `adt_const_params`, `const_param_ty_trait`, `generic_const_parameter_types`
Const-generic constructs worth tracking:
- array lengths: `[T; N]`; `[u8; 2]`; `[12; _]`
- const generic arguments: `<T: ConstParamTy_, const N: usize, const M: [T; N]>`; `::<u8, 2, { [12; _] }>`
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy_`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 14 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

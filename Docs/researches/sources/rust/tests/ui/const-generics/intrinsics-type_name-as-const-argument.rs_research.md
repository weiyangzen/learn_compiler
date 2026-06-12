# Research: sources/rust/tests/ui/const-generics/intrinsics-type_name-as-const-argument.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ [full] check-pass; //@ revisions: full min

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: trait Trait<const S: &'static str> {}`
- `line 12: struct Bug<T>`
- `line 20: fn main() {}`
Compiler feature gates used: `adt_const_params`, `const_type_name`, `core_intrinsics`, `generic_const_exprs`, `unsized_const_params`
Const-generic constructs worth tracking:
- const generic arguments: `<const S: &'static str>`; `<{ std::intrinsics::type_name::<T>`
- where bounds: `where T: Trait<`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 20 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

# Research: sources/rust/tests/ui/const-generics/generic_const_parameter_types/references-parent-generics.rs

## Purpose
This Rust UI test exercises generic const parameters with non-scalar or inferred parameter types. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_parameter_types` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
Harness directives visible in the source: //@ revisions: feat nofeat

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: trait Foo {`
- `line 6: type Assoc<const N: Self>;`
- `line 11: fn foo<T: Foo>() {`
- `line 18: fn main() {}`
Compiler feature gates used: `generic_const_parameter_types`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: Self>`
- associated constants: `::A`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
- Source size: 18 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

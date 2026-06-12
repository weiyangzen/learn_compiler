# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/issue-72819-generic-in-const-eval.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
Harness directives visible in the source: //@ revisions: full min

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: struct Arr<const N: usize>`
- `line 13: enum Assert<const CHECK: bool> {}`
- `line 15: trait IsTrue {}`
- `line 17: impl IsTrue for Assert<true> {}`
- `line 19: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- generic const expressions: `{N < usize::MAX / 2}`
- const generic arguments: `<const N: usize>`; `::<{N < usize::MAX / 2}>`; `<const CHECK: bool>`; `<{usize::MAX}>`
- where bounds: `where Assert::<`
- associated constants: `::MAX`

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
- generic const expression normalization is sensitive to param-env and solver changes.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: UI test source; expected result is inferred by the Rust UI harness and adjacent stderr metadata.
- Source size: 23 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

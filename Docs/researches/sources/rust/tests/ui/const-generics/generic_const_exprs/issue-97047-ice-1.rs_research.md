# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/issue-97047-ice-1.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: pub struct Changes<const CHANGES: &'static [&'static str]>`
- `line 12: impl<const CHANGES: &'static [&'static str]> Changes<CHANGES>`
- `line 16: pub const fn new() -> Self {`
- `line 21: pub fn main() {}`
Compiler feature gates used: `adt_const_params`, `generic_const_exprs`, `unsized_const_params`
Const-generic constructs worth tracking:
- generic const expressions: `{ changes: [0; CHANGES.len()] }`
- array lengths: `[(); CHANGES.len()]`; `[usize; CHANGES.len()]`; `[0; CHANGES.len()]`
- const generic arguments: `<const CHANGES: &'static [&'static str]>`
- where bounds: `where [()`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 21 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

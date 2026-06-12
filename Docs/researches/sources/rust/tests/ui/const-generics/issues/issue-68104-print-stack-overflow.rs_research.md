# Research: sources/rust/tests/ui/const-generics/issues/issue-68104-print-stack-overflow.rs

## Purpose
This Rust UI test exercises regression coverage for a const generics issue with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/issues` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: run-pass test; it is expected to compile and execute successfully.
Harness directives visible in the source: //@ aux-build:impl-const.rs; //@ run-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 10: pub fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- const generic arguments: `::<5>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use impl_const::*`
- `extern crate impl_const`
- `//@ aux-build:impl-const.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- cross-crate metadata serialization can hide failures until the dependent test is built.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: run-pass test; it is expected to compile and execute successfully.
- Source size: 13 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- The primary signal is successful checking/building/running under the UI harness configuration.

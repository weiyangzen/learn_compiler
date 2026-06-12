# Research: sources/rust/tests/ui/const-generics/min_adt_const_params/forbid-non_exhaustive-const-param-ty.rs

## Purpose
This Rust UI test exercises minimal ADT const parameters and ConstParamTy gating. The file is scoped to `sources/rust/tests/ui/const-generics/min_adt_const_params` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ revisions: full min; //@[full] check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 13: pub struct Miow;`
- `line 17: pub enum Enumiow {`
- `line 25: pub enum EnumiowButFine {`
- `line 30: fn main() {}`
Compiler feature gates used: `adt_const_params`, `min_adt_const_params`
Const-generic constructs worth tracking:
- associated constants: `::C`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use std::marker::ConstParamTy`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 30 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

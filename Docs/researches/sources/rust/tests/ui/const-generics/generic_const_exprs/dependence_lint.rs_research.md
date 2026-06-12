# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/dependence_lint.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test with explicit compile flags; result is determined by directives and diagnostics.
Harness directives visible in the source: //@ revisions: full gce; //@ compile-flags: -Zdeduplicate-diagnostics=yes

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: fn foo<T>() {`
- `line 27: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[0; size_of::<*mut T>()]`; `[u8; size_of::<*mut T>()]`; `[0; if false { size_of::<T>() } else { 3 }]`; `[u8; if true { size_of::<T>() } else { 3 }]`
- const generic arguments: `::<*mut T>`; `::<T>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use std::mem::size_of`
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.

## Test/Build Signals
- Harness expectation: UI test with explicit compile flags; result is determined by directives and diagnostics.
- Source size: 27 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

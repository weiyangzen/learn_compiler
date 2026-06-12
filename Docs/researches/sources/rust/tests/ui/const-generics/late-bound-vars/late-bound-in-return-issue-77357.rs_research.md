# Research: sources/rust/tests/ui/const-generics/late-bound-vars/late-bound-in-return-issue-77357.rs

## Purpose
This Rust UI test exercises late-bound lifetime interaction in const generics with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/late-bound-vars` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: known-bug/ICE regression test; the harness preserves currently tracked compiler behavior.
Harness directives visible in the source: //@ known-bug: unknown

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: trait MyTrait<T> {}`
- `line 9: fn bug<'a, T>() -> &'static dyn MyTrait<[(); { |x: &'a u32| { x }; 4 }]> {`
- `line 13: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[(); { |x: &'a u32| { x }; 4 }]`
- const generic arguments: `<[(); { |x: &'a u32| { x }; 4 }]>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: known-bug/ICE regression test; the harness preserves currently tracked compiler behavior.
- Source size: 13 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

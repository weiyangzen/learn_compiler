# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/negative-coherence-ice-140609.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: trait Trait {}`
- `line 7: struct A<const B: bool>;`
- `line 9: trait C {}`
- `line 11: impl<const D: u32> Trait for E<D> where A<{ D <= 2 }>: FnOnce(&isize) {}`
- `line 12: struct E<const D: u32>;`
- `line 14: impl<const D: u32> Trait for E<D> where A<{ D <= 2 }>: C {}`
Compiler feature gates used: `generic_const_exprs`, `with_negative_coherence`
Const-generic constructs worth tracking:
- const generic arguments: `<const B: bool>`; `<const D: u32>`; `<{ D <= 2 }>`
- where bounds: `where A<`

## Control Flow
There is no meaningful runtime control flow beyond item definition and type checking. The harness mainly exercises parsing, lowering, trait solving, const-evaluatability, and diagnostics during compilation.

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
- Source size: 14 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

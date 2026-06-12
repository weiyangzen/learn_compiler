# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/ty-alias-substitution.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: type Alias<T, const N: usize> = [T; N + 1];`
- `line 8: fn foo<const M: usize>() -> Alias<u32, M> where [u8; M + 1]: Sized {`
- `line 12: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[T; N + 1]`; `[u8; M + 1]`; `[0; M + 1]`
- const generic arguments: `<T, const N: usize>`; `<const M: usize>`; `::<0>`
- where bounds: `where [u8`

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

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 14 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

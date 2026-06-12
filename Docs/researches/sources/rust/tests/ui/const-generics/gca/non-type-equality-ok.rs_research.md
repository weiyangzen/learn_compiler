# Research: sources/rust/tests/ui/const-generics/gca/non-type-equality-ok.rs

## Purpose
This Rust UI test exercises generic const argument equality and ambiguity handling. The file is scoped to `sources/rust/tests/ui/const-generics/gca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass; //@ compile-flags: -Znext-solver

## Important APIs/Data Structures
Primary declarations and items:
- `line 9: trait Trait {`
- `line 10: const PROJECTED_A: usize;`
- `line 11: const PROJECTED_B: usize;`
- `line 14: struct StructImpl;`
- `line 15: struct GenericStructImpl<const N: usize>;`
- `line 17: impl Trait for StructImpl {`
- `line 18: const PROJECTED_A: usize = 1;`
- `line 19: const PROJECTED_B: usize = 1;`
- `line 22: impl<const N: usize> Trait for GenericStructImpl<N> {`
- `line 23: const PROJECTED_A: usize = N;`
- `line 24: const PROJECTED_B: usize = N;`
- `line 27: const FREE_A: usize = 1;`
- Additional declarations are present (5 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_args`, `generic_const_items`, `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ <GenericStructImpl<N> as Trait>::PROJECTED_A }`; `{ <StructImpl as Trait>::PROJECTED_A }`; `{ <StructImpl as Trait>::PROJECTED_B }`; `{ <GenericStructImpl<2> as Trait>::PROJECTED_A }`; `{ <GenericStructImpl<2> as Trait>::PROJECTED_B }`
- const generic arguments: `<const N: usize>`; `<{ <GenericStructImpl<N>`; `::<{ <GenericStructImpl<N>`; `<{ T::PROJECTED_A }>`; `::<{ T::PROJECTED_A }>`
- associated constants: `::PROJECTED_A`; `<{ <StructImpl as Trait>::PROJECTED_A`; `<{ <StructImpl as Trait>::PROJECTED_B`; `::PROJECTED_B`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 47 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

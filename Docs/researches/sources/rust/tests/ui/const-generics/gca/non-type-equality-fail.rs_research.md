# Research: sources/rust/tests/ui/const-generics/gca/non-type-equality-fail.rs

## Purpose
This Rust UI test exercises generic const argument equality and ambiguity handling. The file is scoped to `sources/rust/tests/ui/const-generics/gca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ compile-flags: -Znext-solver

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: trait Trait {`
- `line 8: const PROJECTED_A: usize;`
- `line 9: const PROJECTED_B: usize;`
- `line 12: struct StructImpl;`
- `line 13: struct GenericStructImpl<const N: usize>;`
- `line 15: impl Trait for StructImpl {`
- `line 16: const PROJECTED_A: usize = 1;`
- `line 17: const PROJECTED_B: usize = 1;`
- `line 20: impl<const N: usize> Trait for GenericStructImpl<N> {`
- `line 21: const PROJECTED_A: usize = N;`
- `line 22: const PROJECTED_B: usize = N;`
- `line 25: const FREE_A: usize = 1;`
- Additional declarations are present (5 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_args`, `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ <GenericStructImpl<N> as Trait>::PROJECTED_A }`; `{ <GenericStructImpl<N> as Trait>::PROJECTED_B }`
- const generic arguments: `<const N: usize>`; `<{ <GenericStructImpl<N>`; `::<{ <GenericStructImpl<N>`; `<{ T::PROJECTED_A }>`; `::<{ T::PROJECTED_B }>`
- associated constants: `::PROJECTED_A`; `::PROJECTED_B`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 33: ^ ERROR mismatched types`
- `line 38: ^ ERROR mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 44 lines; expected diagnostic markers: 2; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

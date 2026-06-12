# Research: sources/rust/tests/ui/const-generics/gca/ambiguous-on-failed-eval-with-vars-fail.rs

## Purpose
This Rust UI test exercises generic const argument equality and ambiguity handling. The file is scoped to `sources/rust/tests/ui/const-generics/gca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: UI test with explicit compile flags; result is determined by directives and diagnostics.
Harness directives visible in the source: //@ revisions: old next; //@[next] compile-flags: -Znext-solver

## Important APIs/Data Structures
Primary declarations and items:
- `line 13: const FREE<const A: usize>: usize = 10;`
- `line 15: trait Trait {`
- `line 16: const PROJ<const A: usize>: usize;`
- `line 18: struct S;`
- `line 20: impl Trait for S {`
- `line 21: const PROJ<const A: usize>: usize = 10;`
- `line 24: fn free<const N: usize>() -> ([(); N], [(); FREE::<N>]) {`
- `line 28: fn test_free() {`
- `line 34: fn test_free_mismatch() {`
- `line 41: fn proj<const N: usize>() -> ([(); N], [(); <S as Trait>::PROJ::<N>]) {`
- `line 45: fn test_proj() {`
- `line 51: fn test_proj_mismatch() {`
- Additional declarations are present (1 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_args`, `generic_const_items`, `min_generic_const_args`
Const-generic constructs worth tracking:
- array lengths: `[(); N]`; `[(); FREE::<N>]`; `[(); 10]`; `[(); 2]`; `[(); <S as Trait>::PROJ::<N>]`
- const generic arguments: `<const A: usize>`; `<const N: usize>`; `::<N>`
- associated constants: `<S as Trait>::PROJ`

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
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: UI test with explicit compile flags; result is determined by directives and diagnostics.
- Source size: 61 lines; expected diagnostic markers: 0; explicit directives: 2.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.

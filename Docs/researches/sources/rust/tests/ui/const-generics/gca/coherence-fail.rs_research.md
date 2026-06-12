# Research: sources/rust/tests/ui/const-generics/gca/coherence-fail.rs

## Purpose
This Rust UI test exercises generic const argument equality and ambiguity handling. The file is scoped to `sources/rust/tests/ui/const-generics/gca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ compile-flags: -Znext-solver

## Important APIs/Data Structures
Primary declarations and items:
- `line 6: trait Trait1 {}`
- `line 7: type const FOO<const N: usize>: usize = const { N + 1 };`
- `line 8: type const BAR<const N: usize>: usize = const { N + 1 };`
- `line 9: impl Trait1 for [(); FOO::<1>] {}`
- `line 10: impl Trait1 for [(); BAR::<1>] {}`
- `line 14: type const DIV2<const N: usize>: usize = const { N / 2 };`
- `line 15: trait Trait2 {}`
- `line 16: impl Trait2 for [(); DIV2::<2>] {}`
- `line 17: impl Trait2 for [(); DIV2::<3>] {}`
- `line 22: trait Trait3 {}`
- `line 23: type const ADD1<const N: usize>: usize = const { N + 1 };`
- `line 24: type const SUB1<const N: usize>: usize = const { N - 1 };`
- Additional declarations are present (3 more), but the key surface is summarized above.
Compiler feature gates used: `generic_const_args`, `generic_const_items`, `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ N + 1 }`; `{ N / 2 }`; `{ N - 1 }`
- array lengths: `[(); FOO::<1>]`; `[(); BAR::<1>]`; `[(); 2]`; `[(); DIV2::<2>]`; `[(); DIV2::<3>]`
- const generic arguments: `<const N: usize>`; `::<1>`; `::<2>`; `::<3>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 11: ^ ERROR conflicting implementations of trait `Trait1` for type `[(); 2]``
- `line 18: ^ ERROR conflicting implementations of trait `Trait2` for type `[(); 1]``
- `line 27: ^ ERROR conflicting implementations of trait `Trait3` for type `[(); 2]``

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
- Source size: 29 lines; expected diagnostic markers: 3; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

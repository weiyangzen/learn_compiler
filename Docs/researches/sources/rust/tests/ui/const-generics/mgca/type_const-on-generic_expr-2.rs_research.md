# Research: sources/rust/tests/ui/const-generics/mgca/type_const-on-generic_expr-2.rs

## Purpose
This Rust UI test exercises more generic const arguments and typed const argument syntax. The file is scoped to `sources/rust/tests/ui/const-generics/mgca` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: pub trait Tr<const X: usize> {`
- `line 5: type const N1<T>: usize;`
- `line 6: type const N2<const I: usize>: usize;`
- `line 7: type const N3: usize;`
- `line 10: pub struct S;`
- `line 12: impl<const X: usize> Tr<X> for S {`
- `line 13: type const N1<T>: usize = const { std::mem::size_of::<T>() };`
- `line 15: type const N2<const I: usize>: usize = const { I + 1 };`
- `line 17: type const N3: usize = const { 2 & X };`
- `line 21: fn main() {}`
Compiler feature gates used: `generic_const_items`, `min_generic_const_args`
Const-generic constructs worth tracking:
- generic const expressions: `{ I + 1 }`
- const generic arguments: `<const X: usize>`; `<const I: usize>`; `::<T>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 14: ^ ERROR generic parameters may not be used in const operations`
- `line 16: ^ ERROR generic parameters may not be used in const operations`
- `line 18: ^ ERROR generic parameters may not be used in const operations`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- const argument equality and typed const syntax can regress through parser, HIR lowering, or trait-solver changes.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 21 lines; expected diagnostic markers: 3; explicit directives: 0.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

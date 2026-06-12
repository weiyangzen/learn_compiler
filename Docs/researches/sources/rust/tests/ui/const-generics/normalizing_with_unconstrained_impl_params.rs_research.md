# Research: sources/rust/tests/ui/const-generics/normalizing_with_unconstrained_impl_params.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ check-fail

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: impl<'a, T: std::fmt::Debug, const N: usize> Iterator for ConstChunksExact<'a, T, { N }> {`
- `line 6: fn next(&mut self) -> Option<Self::Item> {}`
- `line 9: struct ConstChunksExact<'a, T: '_, const assert: usize> {}`
- `line 13: impl<'a, T: std::fmt::Debug, const N: usize> Iterator for ConstChunksExact<'a, T, {}> {`
- `line 16: type Item = &'a [T; N]; }`
- `line 19: fn main() {}`
Compiler feature gates used: `min_specialization`
Const-generic constructs worth tracking:
- array lengths: `[T; N]`
- const generic arguments: `<'a, T: std::fmt::Debug, const N: usize>`; `<'a, T, { N }>`; `<'a, T: '_, const assert: usize>`; `<'a, T, {}>`
- associated constants: `::D`; `::I`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 5: ^ ERROR not all trait items implemented, missing: `Item` [E0046]`
- `line 7: ^ ERROR mismatched types [E0308]`
- `line 10: ^ ERROR `'_` cannot be used here [E0637]`
- `line 11: | ERROR lifetime parameter `'a` is never used [E0392]`
- `line 12: | ERROR type parameter `T` is never used [E0392]`
- `line 14: ^ ERROR mismatched types [E0308]`
- `line 15: | ERROR the const parameter `N` is not constrained by the impl trait, self type, or predicates [E0207]`
- `line 17: ^ ERROR: `Item` specializes an item from a parent `impl`, but that item is not marked `default``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.
The test references standard/core library items, usually for marker traits, intrinsics, pointer/reference forms, or compile-time size/alignment expressions.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 19 lines; expected diagnostic markers: 8; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

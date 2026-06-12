# Research: sources/rust/tests/ui/const-generics/ice-unexpected-inference-var-122549.rs

## Purpose
This Rust UI test exercises const generics UI coverage with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: trait ConstChunksExactTrait<T> {`
- `line 5: fn const_chunks_exact<const N: usize>(&self) -> ConstChunksExact<'a, T, { N }>;`
- `line 9: impl<T> ConstChunksExactTrait<T> for [T] {}`
- `line 11: struct ConstChunksExact<'rem, T: 'a, const N: usize> {}`
- `line 15: impl<'a, T, const N: usize> Iterator for ConstChunksExact<'a, T, {}> {`
- `line 19: type Item = &'a [T; N];`
- `line 22: fn main() {`
Const-generic constructs worth tracking:
- array lengths: `[T; N]`
- const generic arguments: `<const N: usize>`; `<'a, T, { N }>`; `<'rem, T: 'a, const N: usize>`; `<'a, T, const N: usize>`; `<'a, T, {}>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 6: ^ ERROR undeclared lifetime`
- `line 10: ^ ERROR not all trait items implemented, missing: `const_chunks_exact``
- `line 12: ^ ERROR use of undeclared lifetime name `'a``
- `line 13: ^^ ERROR lifetime parameter`
- `line 14: ^^^ ERROR type parameter`
- `line 16: ^ ERROR the const parameter `N` is not constrained by the impl trait, self type, or predicates`
- `line 17: ^^ ERROR mismatched types`
- `line 18: | ERROR missing: `next``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 30 lines; expected diagnostic markers: 8; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

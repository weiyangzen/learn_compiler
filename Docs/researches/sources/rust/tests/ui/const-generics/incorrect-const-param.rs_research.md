# Research: sources/rust/tests/ui/const-generics/incorrect-const-param.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: struct VecWrapper<T>(Vec<T>);`
- `line 6: impl<T, const N: usize> From<[T; N]> for VecWrapper<T>`
- `line 10: fn from(slice: [T; N]) -> Self {`
- `line 16: impl<T, N: usize> From<[T; N]> for VecWrapper<T> //~ ERROR expected value, found type parameter `N``
- `line 20: fn from(slice: [T; N]) -> Self { //~ ERROR expected value, found type parameter `N``
- `line 26: impl<T, const N> From<[T; N]> for VecWrapper<T> //~ ERROR expected `:`, found `>``
- `line 30: fn from(slice: [T; N]) -> Self {`
- `line 36: impl<T, N> From<[T; N]> for VecWrapper<T> //~ ERROR expected value, found type parameter `N``
- `line 40: fn from(slice: [T; N]) -> Self { //~ ERROR expected value, found type parameter `N``
- `line 45: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[T; N]`
- const generic arguments: `<T, const N: usize>`; `<T, const N>`
- where bounds: `where T: Clone,`; `where //~^ ERROR expected trait, found builtin type `usize` T: Clone,`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 16: ERROR expected value, found type parameter `N``
- `line 17: ^ ERROR expected trait, found builtin type `usize``
- `line 20: ERROR expected value, found type parameter `N``
- `line 26: ERROR expected `:`, found `>``
- `line 36: ERROR expected value, found type parameter `N``
- `line 40: ERROR expected value, found type parameter `N``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 45 lines; expected diagnostic markers: 6; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

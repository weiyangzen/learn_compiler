# Research: sources/rust/tests/ui/const-generics/sneaky-array-repeat-expr.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: trait Trait<const N: usize> {`
- `line 2: const Assoc: usize;`
- `line 5: impl<const N: usize> Trait<N> for () {`
- `line 6: const Assoc: usize = 1;`
- `line 10: pub const fn foo<const N: usize>() where (): Trait<N> {`
- `line 16: trait Trait2<const N: usize> {`
- `line 17: const Assoc2: usize;`
- `line 20: impl<const N: usize> Trait2<N> for () {`
- `line 21: const Assoc2: usize = N - 1;`
- `line 25: pub const fn foo2<const N: usize>() where (): Trait2<N> {`
- `line 31: fn main() {`
Const-generic constructs worth tracking:
- array lengths: `[(); <()>::Assoc]`; `[(); <()>::Assoc2]`
- const generic arguments: `<const N: usize>`; `::<0>`
- where bounds: `where (): Trait<N>`; `where (): Trait2<N>`
- associated constants: `<()>::A`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 12: ^ error: constant expression depends on a generic parameter`
- `line 13: | error: constant expression depends on a generic parameter`
- `line 27: ^ error: constant expression depends on a generic parameter`
- `line 28: | error: constant expression depends on a generic parameter`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 34 lines; expected diagnostic markers: 4; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

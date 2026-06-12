# Research: sources/rust/tests/ui/const-generics/min_const_generics/forbid-non-static-lifetimes.rs

## Purpose
This Rust UI test exercises min const generics restrictions and diagnostics. The file is scoped to `sources/rust/tests/ui/const-generics/min_const_generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 4: fn test<const N: usize>() {}`
- `line 6: fn issue_75323_and_74447_1<'a>() -> &'a () {`
- `line 12: fn issue_75323_and_74447_2() {`
- `line 16: fn issue_75323_and_74447_3() {`
- `line 20: fn issue_73375<'a>() {`
- `line 25: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[(); (|_: &'a u8| (), 0).1]`
- const generic arguments: `<const N: usize>`; `::<{ let _: &'a (); 3 },>`; `::<{ let _: &(); 3 },>`; `::<{ let _: &'static (); 3 },>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 8: ^ ERROR generic parameters may not be used in const operations`
- `line 22: ^ ERROR generic parameters may not be used in const operations`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 25 lines; expected diagnostic markers: 2; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

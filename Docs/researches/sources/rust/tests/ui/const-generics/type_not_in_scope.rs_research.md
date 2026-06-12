# Research: sources/rust/tests/ui/const-generics/type_not_in_scope.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
No explicit `//@` harness directive appears in the source; the test is driven by the source shape and any companion UI expectation files.

## Important APIs/Data Structures
Primary declarations and items:
- `line 1: impl X {`
- `line 3: fn getn<const N: usize>() -> [u8; N] {`
- `line 7: fn getn<const N: cfg_attr>() -> [u8; N] {}`
- `line 11: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[u8; N]`
- const generic arguments: `<const N: usize>`; `::<N>`; `<const N: cfg_attr>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 2: ^ ERROR cannot find type`
- `line 8: ^ ERROR: expected type, found built-in attribute `cfg_attr``
- `line 9: | ERROR: mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 11 lines; expected diagnostic markers: 3; explicit directives: 0.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

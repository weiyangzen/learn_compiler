# Research: sources/rust/tests/ui/const-generics/not_wf_param_in_rpitit.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ edition:2021

## Important APIs/Data Structures
Primary declarations and items:
- `line 3: trait Trait<const N: dyn Trait = bar> {`
- `line 6: async fn a() {}`
- `line 9: fn main() {}`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: dyn Trait = bar>`
- associated constants: `::N`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 4: ^ ERROR: cannot find value `bar` in this scope`
- `line 5: | ERROR: cycle detected when computing type of `Trait::N``

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 9 lines; expected diagnostic markers: 2; explicit directives: 1.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

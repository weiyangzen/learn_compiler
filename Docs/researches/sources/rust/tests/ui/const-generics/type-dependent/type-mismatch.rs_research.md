# Research: sources/rust/tests/ui/const-generics/type-dependent/type-mismatch.rs

## Purpose
This Rust UI test exercises type-dependent const generic expressions. The file is scoped to `sources/rust/tests/ui/const-generics/type-dependent` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ revisions: full min

## Important APIs/Data Structures
Primary declarations and items:
- `line 2: struct R;`
- `line 4: impl R {`
- `line 5: fn method<const N: u8>(&self) -> u8 { N }`
- `line 7: fn main() {`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: u8>`; `::<1u16>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 9: ^ ERROR mismatched types`

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Revision directives mean the same source is compiled in multiple configurations, so diagnostics and behavior may be revision-specific.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 10 lines; expected diagnostic markers: 1; explicit directives: 1.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

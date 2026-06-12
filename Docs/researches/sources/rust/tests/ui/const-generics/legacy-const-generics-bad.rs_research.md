# Research: sources/rust/tests/ui/const-generics/legacy-const-generics-bad.rs

## Purpose
This Rust UI test exercises const generics UI coverage. The file is scoped to `sources/rust/tests/ui/const-generics` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ aux-build:legacy-const-generics.rs

## Important APIs/Data Structures
Primary declarations and items:
- `line 5: fn foo<const N: usize>() {`
- `line 16: fn main() {}`
Const-generic constructs worth tracking:
- const generic arguments: `<const N: usize>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 8: ^ ERROR attempt to use a non-constant value in a constant`
- `line 13: ^ ERROR generic parameters may not be used in const operations`

## Dependencies
Source-level dependencies and harness links:
- `extern crate legacy_const_generics`
- `//@ aux-build:legacy-const-generics.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 16 lines; expected diagnostic markers: 2; explicit directives: 1.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

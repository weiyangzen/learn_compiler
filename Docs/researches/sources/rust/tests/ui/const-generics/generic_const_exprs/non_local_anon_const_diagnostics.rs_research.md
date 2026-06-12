# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/non_local_anon_const_diagnostics.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ aux-build:anon_const_non_local.rs

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: fn bar<const M: usize>()`
- `line 16: fn main() {}`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[(); M + 1]`
- const generic arguments: `<const M: usize>`; `::<M>`
- where bounds: `where [()`
- associated constants: `::F`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 13: ^ ERROR: mismatched types`

## Dependencies
Source-level dependencies and harness links:
- `extern crate anon_const_non_local`
- `//@ aux-build:anon_const_non_local.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.
- generic const expression normalization is sensitive to param-env and solver changes.
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 16 lines; expected diagnostic markers: 1; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/feature-attribute-missing-in-dependent-crate-ice.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation with regression/ICE prevention focus. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
Harness directives visible in the source: //@ aux-build:feature-attribute-missing-in-dependent-crate-ice-aux.rs

## Important APIs/Data Structures
Primary declarations and items:
- `line 10: struct Wrapper<const F: usize>(i64);`
- `line 12: impl<const F: usize> aux::FromSlice for Wrapper<F> {`
- `line 13: fn validate_slice(_: &[[u8; Self::SIZE]]) -> Result<(), aux::Error> {`
- `line 19: fn main() {}`
Const-generic constructs worth tracking:
- array lengths: `[[u8; Self::SIZE]`
- const generic arguments: `<const F: usize>`
- associated constants: `::F`; `::SIZE`; `::E`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Expected diagnostic flow is encoded inline with `//~` markers. Notable annotations include:
- `line 14: ^ ERROR generic `Self``

## Dependencies
Source-level dependencies and harness links:
- `extern crate feature_attribute_missing_in_dependent_crate_ice_aux as aux`
- `//@ aux-build:feature-attribute-missing-in-dependent-crate-ice-aux.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- diagnostic wording or span changes can invalidate stderr expectations even when semantic behavior is unchanged.
- generic const expression normalization is sensitive to param-env and solver changes.
- cross-crate metadata serialization can hide failures until the dependent test is built.
- the file captures a narrow historical regression and may fail by reintroducing an ICE rather than a normal diagnostic.

## Test/Build Signals
- Harness expectation: compile-fail UI test; inline `//~` annotations describe expected diagnostics.
- Source size: 19 lines; expected diagnostic markers: 1; explicit directives: 1.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- Any compiler change touching this area should compare the emitted stderr against the annotated diagnostics for span and wording stability.

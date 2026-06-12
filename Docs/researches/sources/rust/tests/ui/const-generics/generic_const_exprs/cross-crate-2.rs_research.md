# Research: sources/rust/tests/ui/const-generics/generic_const_exprs/cross-crate-2.rs

## Purpose
This Rust UI test exercises generic const expression well-formedness and evaluation. The file is scoped to `sources/rust/tests/ui/const-generics/generic_const_exprs` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: check-pass test; it is expected to type-check without codegen.
Harness directives visible in the source: //@ check-pass; //@ aux-build: cross-crate-2.rs

## Important APIs/Data Structures
Primary declarations and items:
- `line 8: fn main() {`
Const-generic constructs worth tracking:
- const generic arguments: `::<7>`
- associated constants: `::F`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
Source-level dependencies and harness links:
- `use cross_crate_2::Foo`
- `extern crate cross_crate_2`
- `//@ aux-build: cross-crate-2.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- generic const expression normalization is sensitive to param-env and solver changes.
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: check-pass test; it is expected to type-check without codegen.
- Source size: 10 lines; expected diagnostic markers: 0; explicit directives: 2.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- The primary signal is successful checking/building/running under the UI harness configuration.

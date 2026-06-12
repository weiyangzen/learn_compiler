# Research: sources/rust/tests/ui/const-generics/type-dependent/non-local.rs

## Purpose
This Rust UI test exercises type-dependent const generic expressions. The file is scoped to `sources/rust/tests/ui/const-generics/type-dependent` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: run-pass test; it is expected to compile and execute successfully.
Harness directives visible in the source: //@ aux-build:type_dependent_lib.rs; //@ run-pass

## Important APIs/Data Structures
Primary declarations and items:
- `line 7: fn main() {`
Const-generic constructs worth tracking:
- const generic arguments: `::<42>`; `::<7>`; `::<19>`; `::<1337>`; `::<96>`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.
Runtime checks or assertions appear in the source, so run-pass behavior also validates the computed values after monomorphization.

## Dependencies
Source-level dependencies and harness links:
- `use type_dependent_lib::*`
- `extern crate type_dependent_lib`
- `//@ aux-build:type_dependent_lib.rs`

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
Auxiliary crate directives make this file part of a cross-crate scenario; changes must keep the auxiliary source and consuming test aligned.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- cross-crate metadata serialization can hide failures until the dependent test is built.

## Test/Build Signals
- Harness expectation: run-pass test; it is expected to compile and execute successfully.
- Source size: 21 lines; expected diagnostic markers: 0; explicit directives: 2.
- Build ordering depends on `aux-build` directives, so the auxiliary crate must be compiled before the consumer test.
- The primary signal is successful checking/building/running under the UI harness configuration.

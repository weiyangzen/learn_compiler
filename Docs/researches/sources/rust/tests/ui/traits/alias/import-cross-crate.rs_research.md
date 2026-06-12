# Research: sources/rust/tests/ui/traits/alias/import-cross-crate.rs

## Purpose
This source is a runtime pass coverage case for trait aliases, centered on `import-cross-crate` and trait-alias parsing, expansion, object use, and obligation assembly.

## Important APIs/Data Structures
- declared items include `fn main`.
- imports/crates: `extern crate greeter;`, `use greeter::{Greet, Hi};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- harness directives: `aux-build:greeter.rs`.
- source imports/crates: `extern crate greeter;`; `use greeter::{Greet, Hi};`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- auxiliary crate build order and crate metadata must remain aligned with the main test.

## Test/Build Signals
- UI directives/signals: `run-pass`; `aux-build:greeter.rs`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 13 line(s); this report was generated from the listed source file only.

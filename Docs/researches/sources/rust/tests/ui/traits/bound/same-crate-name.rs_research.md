# Research: sources/rust/tests/ui/traits/bound/same-crate-name.rs

## Purpose
This source is a negative diagnostic coverage case for trait bound placement, centered on `same-crate-name` and bound attachment to items, generics, and cross-crate items.

## Important APIs/Data Structures
- declared items include `fn main`.
- imports/crates: `extern crate crate_a2 as a;`, `extern crate crate_a1 as a;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 4 compiler error site(s).

## Dependencies
- harness directives: `aux-build:crate_a1.rs`; `aux-build:crate_a2.rs`.
- source imports/crates: `extern crate crate_a2 as a;`; `extern crate crate_a1 as a;`.

## Integration Points
- This report should be read as a leaf UI test tied to bound attachment to items, generics, and cross-crate items. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- auxiliary crate build order and crate metadata must remain aligned with the main test.

## Test/Build Signals
- UI directives/signals: `aux-build:crate_a1.rs`; `aux-build:crate_a2.rs`; `dont-require-annotations: HELP`; `dont-require-annotations: NOTE`.
- expected diagnostics: ERROR=4, HELP=5, NOTE=4.
- diagnostic examples: `ERROR: E0277`; `NOTE: there are multiple different versions of crate `crate_a1` in the dependency graph`; `HELP: you can use `cargo tree` to explore your dependency tree`; `ERROR: E0277`; `NOTE: there are multiple different versions of crate `crate_a1` in the dependency graph`.
- Source size: 63 line(s); this report was generated from the listed source file only.

# Research: sources/rust/tests/ui/traits/alias/cross-crate.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `cross-crate` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `fn use_alias`, `fn main`.
- unstable features: `trait_alias`.
- imports/crates: `extern crate send_sync;`, `use std::rc::Rc;`, `use send_sync::SendSync;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `aux-build:send_sync.rs`.
- source imports/crates: `extern crate send_sync;`; `use std::rc::Rc;`; `use send_sync::SendSync;`.
- feature gates: `trait_alias`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `aux-build:send_sync.rs`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: the trait bound `Rc<u32>: SendSync` is not satisfied [E0277]`; `ERROR: the trait bound `Rc<u32>: SendSync` is not satisfied [E0277]`.
- Source size: 17 line(s); this report was generated from the listed source file only.

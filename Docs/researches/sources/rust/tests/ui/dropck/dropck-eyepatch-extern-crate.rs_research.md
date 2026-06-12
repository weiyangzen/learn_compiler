# Research: sources/rust/tests/ui/dropck/dropck-eyepatch-extern-crate.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `dropck-eyepatch-extern-crate.rs` (dropck eyepatch extern crate). It carries expected diagnostics such as `ERROR `c_shortest` does not live long enough`.

## Important APIs/Data Structures
- Functions/methods: `main`, `use_imm`.
- Expected diagnostics: `ERROR `c_shortest` does not live long enough`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `other::{Dt,Dr,Pt,Pr,St,Sr}`, `std::cell::Cell`.
- declares extern crates `dropck_eyepatch_extern_crate`.
- compiletest auxiliary directives: `aux-build:dropck_eyepatch_extern_crate.rs`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:dropck_eyepatch_extern_crate.rs`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 82 line(s), so review should focus on the local regression rather than broad project behavior.

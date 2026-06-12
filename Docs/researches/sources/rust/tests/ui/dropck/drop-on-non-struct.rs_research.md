# Research: sources/rust/tests/ui/dropck/drop-on-non-struct.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `drop-on-non-struct.rs` (drop on non struct). It carries expected diagnostics such as `ERROR the `Drop` trait may only be implemented for local structs, enums, and unions`, `ERROR E0117`, `ERROR cannot find type `Nonexistent``.

## Important APIs/Data Structures
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for &'a mut isize`, `Drop for Nonexistent`.
- Expected diagnostics: `ERROR the `Drop` trait may only be implemented for local structs, enums, and unions`, `ERROR E0117`, `ERROR cannot find type `Nonexistent``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 3 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 3 marker(s) are present.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.

# Research: sources/rust/tests/ui/dropck/drop-with-active-borrows-2.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `drop-with-active-borrows-2.rs` (drop with active borrows 2). It carries expected diagnostics such as `ERROR cannot return value referencing local variable `raw_lines``.

## Important APIs/Data Structures
- Functions/methods: `read_lines_borrowed`, `main`.
- Expected diagnostics: `ERROR cannot return value referencing local variable `raw_lines``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 9 line(s), so review should focus on the local regression rather than broad project behavior.

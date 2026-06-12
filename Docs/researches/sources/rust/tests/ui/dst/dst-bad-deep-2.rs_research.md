# Research: sources/rust/tests/ui/dst/dst-bad-deep-2.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-bad-deep-2.rs` (dst bad deep 2). It carries expected diagnostics such as `ERROR the size for values of type`.

## Important APIs/Data Structures
- Types/traits/unions: `Fat`.
- Functions/methods: `main`.
- Expected diagnostics: `ERROR the size for values of type`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 13 line(s), so review should focus on the local regression rather than broad project behavior.

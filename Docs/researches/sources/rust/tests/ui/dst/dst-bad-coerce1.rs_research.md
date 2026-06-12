# Research: sources/rust/tests/ui/dst/dst-bad-coerce1.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-bad-coerce1.rs` (dst bad coerce1). It carries expected diagnostics such as `ERROR mismatched types`, `ERROR `Foo: Bar` is not satisfied`.

## Important APIs/Data Structures
- Types/traits/unions: `Fat`, `Foo`, `Bar`.
- Functions/methods: `main`.
- Expected diagnostics: `ERROR mismatched types`, `ERROR `Foo: Bar` is not satisfied`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 22 line(s), so review should focus on the local regression rather than broad project behavior.

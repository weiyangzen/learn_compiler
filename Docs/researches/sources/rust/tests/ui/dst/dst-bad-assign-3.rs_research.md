# Research: sources/rust/tests/ui/dst/dst-bad-assign-3.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-bad-assign-3.rs` (dst bad assign 3). It carries expected diagnostics such as `ERROR mismatched types`, `NOTE expected `dyn ToBar`, found `Bar1``, `NOTE expected trait object `dyn ToBar``, plus 2 more.

## Important APIs/Data Structures
- Types/traits/unions: `Fat`, `Bar`, `Bar1`, `ToBar`.
- Functions/methods: `to_bar`, `to_val`, `main`.
- Impl blocks of interest: `ToBar for Bar1`.
- Attributes/directives in code: `derive`.
- Expected diagnostics: `ERROR mismatched types`, `NOTE expected `dyn ToBar`, found `Bar1``, `NOTE expected trait object `dyn ToBar``, `NOTE found struct `Bar1``, `ERROR the size for values of type`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 5 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Compiletest directives visible in the source: `dont-require-annotations: NOTE`.
- Expected diagnostics are part of the pass condition: 5 marker(s) are present.
- The source has 39 line(s), so review should focus on the local regression rather than broad project behavior.

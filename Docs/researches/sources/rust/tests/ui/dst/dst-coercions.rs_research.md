# Research: sources/rust/tests/ui/dst/dst-coercions.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-coercions.rs` (dst coercions). It carries expected diagnostics such as `WARN method `dummy` is never used`.

## Important APIs/Data Structures
- Types/traits/unions: `S`, `T`.
- Functions/methods: `main`.
- Impl blocks of interest: `T for S`.
- Expected diagnostics: `WARN method `dummy` is never used`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 27 line(s), so review should focus on the local regression rather than broad project behavior.

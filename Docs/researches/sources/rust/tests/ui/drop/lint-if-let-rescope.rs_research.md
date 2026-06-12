# Research: sources/rust/tests/ui/drop/lint-if-let-rescope.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `lint-if-let-rescope.rs` (lint if let rescope). It carries expected diagnostics such as `ERROR: `if let` assigns a shorter lifetime since Edition 2024`, `WARN: this changes meaning in Rust 2024`, `HELP: a `match` with a single arm can preserve the drop order up to Edition 2021`, plus 1 more.

## Important APIs/Data Structures
- Types/traits/unions: `Droppy`.
- Functions/methods: `droppy`, `drop`, `get`, `main`.
- Constants/statics: `const fn`.
- Impl blocks of interest: `Drop for Droppy`, `Droppy`.
- Feature gates: `stmt_expr_attributes`.
- Attributes/directives in code: `rustfmt::skip`, `#![deny]`.
- Expected diagnostics: `ERROR: `if let` assigns a shorter lifetime since Edition 2024`, `WARN: this changes meaning in Rust 2024`, `HELP: a `match` with a single arm can preserve the drop order up to Edition 2021`, `HELP: the value is now dropped here in Edition 2024`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 4 diagnostic marker(s) identify where compilation must fail or warn.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.

## Dependencies
- requires feature gates `stmt_expr_attributes`.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-rustfix`.
- Expected diagnostics are part of the pass condition: 4 marker(s) are present.
- The source has 115 line(s), so review should focus on the local regression rather than broad project behavior.

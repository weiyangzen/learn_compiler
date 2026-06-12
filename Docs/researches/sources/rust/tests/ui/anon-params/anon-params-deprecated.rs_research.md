# Research: sources/rust/tests/ui/anon-params/anon-params-deprecated.rs

## Purpose
This UI test fixture exercises anonymous parameter linting and edition compatibility in `anon-params-deprecated.rs`. Its local comment context identifies the scenario as: "Test for the anonymous_parameters deprecation lint (RFC 1685)".

## Important APIs/Data Structures
Declared items include `foo`, `bar_with_default_impl`, `main`, `T`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![warn(anonymous_parameters)]`
- `edition:2015`

## Integration Points
It integrates with the Rust UI `anon-params` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: check-pass; edition:2015. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.

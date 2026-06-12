# Research: sources/rust/tests/ui/anon-params/anon-params-edition-hygiene.rs

## Purpose
This UI test fixture exercises anonymous parameter linting and edition compatibility in `anon-params-edition-hygiene.rs`. Its local comment context identifies the scenario as: "This warning is still surfaced".

## Important APIs/Data Structures
Declared items include `main`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:2018`
- `aux-build:anon-params-edition-hygiene.rs`
- `#![allow(anonymous_parameters)]`
- `extern crate anon_params_edition_hygiene`

## Integration Points
It depends on auxiliary crates declared by `aux-build:anon-params-edition-hygiene.rs`.

## Risks
edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: check-pass; edition:2018; aux-build:anon-params-edition-hygiene.rs. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.

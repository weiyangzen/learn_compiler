# Research: sources/rust/tests/ui/anon-params/auxiliary/anon-params-edition-hygiene.rs

## Purpose
This UI test fixture exercises anonymous parameter linting and edition compatibility in `anon-params-edition-hygiene.rs`. It preserves a focused regression or parser/type-checker behavior under compiletest.

## Important APIs/Data Structures
Declared items include `method`, `main`, `Trait1`, `Trait2`, `generate_trait_2015_ident`, `generate_trait_2015_tt`.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:2015`

## Integration Points
As an auxiliary crate, it is built to support sibling UI tests rather than to provide standalone assertions.

## Risks
edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition:2015. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.

# Research: sources/rust-clippy/tests/ui/wrong_self_conventions_mut.rs

## Purpose
Specific coverage for `to_*` and `to_*_mut` naming with mutable versus shared receivers.

## Important APIs/Data Structures
Primary lint: `clippy::wrong_self_convention`. Defines enum `Test<T>` with methods returning mutable and shared slices.

## Control Flow
`to_many(&mut self)` and `to_many_mut(&self)` intentionally invert the convention and trigger diagnostics.

## Dependencies
Uses slice references and match over enum variants.

## Integration Points
Checks suffix-sensitive receiver convention logic.

## Risks
The lint must recognize `_mut` as a meaningful suffix rather than applying only the `to_` prefix rule.

## Test/Build Signals
UI comments mark both convention violations.

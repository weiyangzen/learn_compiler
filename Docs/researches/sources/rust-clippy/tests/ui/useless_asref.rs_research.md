# Research: sources/rust-clippy/tests/ui/useless_asref.rs

## Purpose
Covers redundant `as_ref` and `as_mut` calls on references, nested references, generic same-type conversions, and `Option::as_ref().map(Clone::clone)` patterns.

## Important APIs/Data Structures
Primary lint: `clippy::useless_asref`. Uses helper functions accepting `&str`, slices, mutable slices, generic `Debug` references, `FakeAsRef`, `MoreRef`, `Arc`, `Rc`, and weak pointer clone functions.

## Control Flow
`not_ok`, `generic_not_ok`, `foo`, and `issue12135` trigger diagnostics. `ok`, `generic_ok`, custom `as_ref`, and smart-pointer clone cases are controls.

## Dependencies
Depends on standard `AsRef`, `AsMut`, `Deref`, `Debug`, `Rc`, `Arc`, and Clippy UI comments.

## Integration Points
Exercises type adjustment, autoderef/autoref, closure mapping, generic bounds, and known regressions for smart pointer clone methods.

## Risks
Suggestions can change ownership, mutability, or method dispatch if generic and custom `as_ref` cases are not separated carefully.

## Test/Build Signals
`deny(clippy::useless_asref)` makes every marked diagnostic mandatory in UI testing.

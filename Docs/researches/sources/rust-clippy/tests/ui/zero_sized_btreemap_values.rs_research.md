# Research: sources/rust-clippy/tests/ui/zero_sized_btreemap_values.rs

## Purpose
Tests warnings for `BTreeMap<K, ()>` and nested uses where a set-like type would better represent zero-sized values.

## Important APIs/Data Structures
Primary lint: `clippy::zero_sized_map_values`. Uses `std::collections::BTreeMap` in consts, statics, type aliases, enum variants, struct fields, trait methods, impl methods, function signatures, locals, and `collect`.

## Control Flow
Every type position using `BTreeMap<_, ()>` is marked; corresponding `usize` value maps are controls.

## Dependencies
Depends on type traversal through declarations and inferred collection types.

## Integration Points
Validates the lint across API surfaces, associated type outputs, and local expressions.

## Risks
Must avoid duplicate or missing diagnostics while traversing nested containers.

## Test/Build Signals
UI comments mark all expected `zero_sized_map_values` diagnostics.

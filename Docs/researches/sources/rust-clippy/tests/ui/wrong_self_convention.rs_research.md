# Research: sources/rust-clippy/tests/ui/wrong_self_convention.rs

## Purpose
Broad test for method names such as `as_`, `into_`, `is_`, `to_`, and `from_` having conventional receiver forms in inherent impls and traits.

## Important APIs/Data Structures
Primary lint: `clippy::wrong_self_convention`. Defines `Foo`, `Bar`, traits in `issue6307`, boxed/Rc/Arc self receivers, async method controls, and Copy vs non-Copy `to_` cases.

## Control Flow
Methods with mismatched receiver convention are marked. Controls include allowed function-level attributes, suffix-only names, `to_mut`, smart pointer self receivers, async into methods, and no-self helpers.

## Dependencies
Uses standard smart pointers, async functions, trait definitions, and receiver type analysis.

## Integration Points
Validates convention rules across public/private methods, Copy types, trait items, and special self receiver forms.

## Risks
The lint can be noisy if it ignores trait requirements, async ownership, smart pointer receivers, or Copy-specific conventions.

## Test/Build Signals
UI output checks all marked convention violations.

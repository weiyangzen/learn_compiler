# Research: sources/rust/src/tools/clippy/clippy_lints/src/exhaustive_items.rs

## Purpose
Implements `EXHAUSTIVE_ENUMS` and `EXHAUSTIVE_STRUCTS`, restriction lints for exported enums and structs lacking `#[non_exhaustive]`.

## Important APIs/Data Structures
`ExhaustiveItems` is a `LateLintPass`. It inspects `ItemKind::Enum` and `ItemKind::Struct`, field default state, field visibility, item attributes, and effective visibility.

## Control Flow
`check_item` selects the lint based on item kind. Structs with defaulted fields are skipped. Exported items without `#[non_exhaustive]` are linted only if all fields are public. The diagnostic suggests inserting the attribute at the item start with preserved indentation.

## Dependencies
Uses `clippy_utils::source::indent_of`, rustc `find_attr`, `effective_visibilities`, HIR item data, and suggestion diagnostics.

## Integration Points
Runs after visibility calculation and HIR attribute availability. It is intended for public API stability policies.

## Risks
The suggestion is `MaybeIncorrect` because adding `#[non_exhaustive]` changes downstream construction and matching behavior. Private fields already make structs non-exhaustive to downstream crates.

## Test/Build Signals
Tests should cover exported/private enums and structs, existing `#[non_exhaustive]`, private fields, defaulted fields, indentation of suggestions, and visibility edge cases.

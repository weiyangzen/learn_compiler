# Research: sources/rust-clippy/clippy_lints/src/default_constructed_unit_structs.rs

## Purpose
This file implements `DEFAULT_CONSTRUCTED_UNIT_STRUCTS`, which detects `Default::default()` or `Type::default()` calls that construct unit structs and suggests using the unit struct constructor directly.

## Important APIs and Data Structures
- `DefaultConstructedUnitStructs` is a stateless late lint pass.
- `is_alias` checks whether the base type path is a type alias, which cannot always be used directly as a constructor.
- `check_expr` recognizes zero-argument calls to the `default_fn` diagnostic item and validates the resulting ADT.

## Control Flow
The pass matches call expressions whose callee is a type-relative path to `default`. It rejects type aliases, resolves the callee to `Default::default`, verifies the expression type is a unit struct ADT with a const constructor and no non-exhaustive field list, rejects macro expansions and inferred placeholder type bases, then emits multipart removals that delete the `::default()` call and any surrounding qualified path angle bracket.

## Dependencies
The file uses Clippy diagnostics, source-text checks, and type alias detection. Rustc dependencies include HIR expressions, type paths, resolved definitions, ADT type information, variant constructor metadata, and diagnostic symbols.

## Integration Points
This standalone late lint pass emits `DEFAULT_CONSTRUCTED_UNIT_STRUCTS`. It overlaps conceptually with `default.rs` but targets only unit struct construction and produces a different replacement.

## Risks
Type aliases and placeholder inferred types are explicitly excluded because replacing a default call with a bare type path can fail to compile. Span manipulation around `<Type as Default>::default()` is delicate, especially when source formatting is unusual.

## Test and Build Signals
Tests should cover unit structs, tuple and braced structs, aliases, fully qualified default calls, inferred placeholders, macro expansion suppression, and non-exhaustive unit-like variants. Build signals include rustc changes in constructor metadata and HIR qualified paths.

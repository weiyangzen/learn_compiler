# Research: sources/rust-clippy/clippy_lints/src/return_self_not_must_use.rs

## Purpose
This file implements `RETURN_SELF_NOT_MUST_USE`, which warns when an exported public method takes `self` and returns `Self` but neither the method nor the type is marked `#[must_use]`.

## Important APIs/Data Structures
The core helper is `check_method`, shared by inherent methods and trait items. It uses function declarations, owner ids, effective visibility, return type lookup, first-argument type lookup, attribute lookup, and `is_must_use_ty`.

## Control Flow
`check_fn` handles inherent methods only, skipping free functions, associated functions without self, and trait impl methods. `check_trait_item` handles trait method declarations. `check_method` filters macro spans, non-exported methods, existing `#[must_use]`, non-public visibility, non-`Self` return types, and `Self` types already marked must-use before emitting help.

## Dependencies
The file depends on Clippy utilities for return and argument types, rustc visibility/effective visibility, HIR attrs, trait item data, and must-use type detection.

## Integration Points
It crosses inherent impl and trait definition traversal, but deliberately avoids trait implementation methods because the attribute belongs on the trait method definition.

## Risks
The lint is policy-heavy: some fluent APIs intentionally allow ignored returned values. Visibility filtering limits noise to public exported APIs.

## Test/Build Signals
Tests should include inherent methods, trait methods, trait impls, private methods, exported/public combinations, methods with existing `#[must_use]`, must-use types, and reference returns. Build risks include owner-id, visibility, and return-type utility changes.

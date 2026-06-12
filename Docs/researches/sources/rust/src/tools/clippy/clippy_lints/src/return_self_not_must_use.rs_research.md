# Research: sources/rust/src/tools/clippy/clippy_lints/src/return_self_not_must_use.rs

## Purpose
Implements `RETURN_SELF_NOT_MUST_USE`, warning when public methods returning `Self` lack `#[must_use]`.

## Important APIs/Data Structures
`check_method` centralizes checks for both inherent methods and trait methods. It uses `return_ty`, `nth_arg`, and `is_must_use_ty` to compare receiver type and return type.

## Control Flow
`check_fn` handles inherent methods only, excluding trait impl methods. `check_trait_item` handles trait method declarations. `check_method` requires implicit self, exported/public visibility, no existing `#[must_use]`, returned `Self`, and `Self` not already must-use.

## Dependencies
Uses rustc HIR function and trait item callbacks, effective visibility, attributes, type helpers, and Clippy diagnostics.

## Integration Points
Applies to exported inherent methods and trait definitions, placing responsibility on trait definitions rather than implementations.

## Risks
Visibility and `Self` equality checks must avoid linting constructors or associated functions without `self`. Types already marked `#[must_use]` should suppress method-level noise.

## Test/Build Signals
Tests should cover public/private methods, exported/non-exported items, trait declarations versus trait impls, existing must-use attrs, must-use return types, references to `Self`, constructors, and macro spans.

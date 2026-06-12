# Research: sources/rust/compiler/rustc_builtin_macros/src/cfg_accessible.rs

## Purpose
Implements the experimental `#[cfg_accessible(path)]` attribute, conditionally retaining an item when the resolver can access the given path.

## Important APIs/Data Structures
- `Expander` implements `MultiItemModifier`.
- `validate_input` validates that the attribute has exactly one word-style path argument.
- Uses resolver API `cfg_accessible` returning `Ok(bool)` or `Indeterminate`.

## Control flow
Expansion first validates the builtin attribute shape and then validates the argument list. Invalid input returns no items after diagnostics. For a valid path, the resolver decides accessibility: true keeps the item, false removes it, indeterminate retries unless force mode is active. In force mode, indeterminate emits a diagnostic and keeps the item.

## Dependencies
Depends on `rustc_attr_parsing::validate_attr`, `rustc_expand::base::{MultiItemModifier, Indeterminate}`, `rustc_feature::AttributeTemplate`, resolver integration through `ExtCtxt`, and local diagnostics.

## Integration points
Integrated into macro expansion as a multi-item modifier and into name resolution through `ecx.resolver.cfg_accessible`. Its retry behavior cooperates with expansion ordering when accessibility cannot yet be determined.

## Risks
Incorrect retry/force-mode handling could drop items prematurely or loop expansion. Argument validation must distinguish literals, missing paths, multiple paths, and paths with arguments. Since the decision depends on resolver state, changes in name-resolution timing are risky.

## Test/build signals
Tests should cover accessible and inaccessible paths, unresolved/indeterminate paths, invalid attribute arguments, force-mode diagnostics, and interaction with macro-generated items.

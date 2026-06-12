# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/derive.rs

## Purpose
This module completes entries inside `#[derive(...)]`, including derive macros from scope and grouped suggestions for standard derives that require companion derives.

## Important APIs/data structures
- `complete_derive_path` is the entry point.
- `DeriveDependencies` and `DEFAULT_DERIVE_DEPENDENCIES` define standard derive dependency groups such as `Copy` with `Clone` and `Ord` with `PartialOrd`, `Eq`, and `PartialEq`.
- `ExistingDerives` filters already-present derive macros.

## Control flow
Qualified derives traverse the resolved module scope, adding derive macros not already present and submodules. Absolute paths add crate roots. Unqualified completion processes all names; modules are added, non-core derive macros are rendered directly, and core/std derives with dependency metadata are displayed as grouped labels that omit already-existing dependencies. The function also adds `self::`, `crate::`, and possibly `super::` keywords in unqualified contexts.

## Dependencies
The module depends on HIR scope definitions, macro metadata (`is_derive`, module and crate), docs via `HasDocs`, and shared completion context/path context types.

## Integration points
`attribute.rs` reexports `complete_derive_path`, and `completions.rs` invokes it for `PathKind::Derive`. Rendered items go through `Completions::add_macro` or direct `CompletionItem` construction.

## Risks
Dependency grouping is hard-coded for standard derives and may need updates if derive relationships change. Existing-derive filtering depends on macro identity and displayed names. Core/std detection uses the macro's crate compared to `ctx.famous_defs().core()`, so non-standard reexports may not receive dependency grouping.

## Test/build signals
No inline tests are present. Expected tests should validate duplicate filtering, qualified paths, module suggestions, grouped standard derives, and doc propagation.

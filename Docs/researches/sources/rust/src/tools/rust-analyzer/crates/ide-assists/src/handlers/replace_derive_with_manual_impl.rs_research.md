# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_derive_with_manual_impl.rs

## Purpose
Implements `replace_derive_with_manual_impl`, an assist that removes one trait from a `#[derive(...)]` attribute and inserts a manual `impl Trait for Type` block. When the trait is known, it can generate required associated items and some trait-specific bodies.

## Important APIs/data structures
- `replace_derive_with_manual_impl(acc, ctx)` is the assist entry point.
- `add_assist` registers one assist variant for a resolved trait path or a fallback unresolved path.
- `impl_def_from_trait` builds a populated impl from HIR trait metadata when available.
- `update_attribute` removes the selected derive path or deletes the entire derive attribute when it was the only derive.
- HIR and ide-db APIs include `hir::InFile`, `ModuleDef`, `items_locator::items_with_name`, `NameToImport`, and module `find_path`.
- Utility APIs include `generate_trait_impl`, `generate_trait_impl_with_item`, `filter_assoc_items`, `add_trait_assoc_items_to_impl`, `gen_trait_fn_body`, `DefaultMethods`, and `IgnoreAssocItems`.
- `mod_path_to_ast_with_factory`, `SyntaxFactory`, `SyntaxEditor`, and snippet builder APIs generate and annotate the impl.

## Control flow
1. Finds an attribute at the cursor and confirms it originates from a derive-attribute pseudo expansion.
2. Maps the macro expansion call node back to the real source attribute and rejects macro files.
3. Collects current derive paths from the pseudo expansion.
4. Locates the real `#[derive(...)]` attribute, annotated ADT, and token tree arguments.
5. Determines current module, crate, edition, and import path config.
6. Searches the current crate's item locator for traits matching the selected derive path name and finds usable paths to them from the current module.
7. For each resolved trait, registers an assist; if none are found, registers a fallback assist using the existing derive path text.
8. On edit, computes the replacement trait path, generates a manual impl, updates/removes the derive attribute, inserts the impl after the ADT, and places snippets/tabstops in generated items when configured.
9. `impl_def_from_trait` filters required trait items, generates a base impl, inserts trait assoc items, and optionally replaces the first generated function body with a trait-aware body.

## Dependencies
- Depends on macro expansion metadata for derive pseudo attributes.
- Depends on item location and module path search to resolve derive names to traits.
- Depends on trait generation utilities shared with other assists.
- Depends on syntax token-tree construction to rewrite derive attribute arguments.
- Uses snippet capability from assist config for better editor interaction.

## Integration points
- Registered as `AssistId::refactor("replace_derive_with_manual_impl")`.
- Integrates with rust-analyzer's minicore/test trait models and real HIR trait metadata.
- Generated impl insertion uses `Position::after(adt.syntax())`, making the impl adjacent to the annotated type.
- Shares trait impl generation utilities with assists that add missing impl items.

## Risks
- Macro-file support is explicitly rejected.
- Trait lookup by derive path name can find multiple traits and therefore produces multiple assist variants.
- When trait metadata is unavailable, fallback impl generation cannot populate required items.
- Updating derive attributes by textual path equality may be sensitive to path aliases or equivalent paths spelled differently.
- Generated bodies for traits like `Debug`, `Default`, `Hash`, `Clone`, `PartialEq`, and `PartialOrd` must preserve semantics across structs, tuple structs, unit structs, enums, generics, and where clauses.

## Test/build signals
- The test module is large and covers generated manual impls for `Debug`, `Default`, `Hash`, `Clone`, `PartialOrd`, and `PartialEq`, including records, tuples, unit structs, enums, generics, bounds, where clauses, custom trait paths, existing multiple derives, unresolved traits, snippets, and macro rejection.
- Uses `check_assist`, `check_assist_no_snippet_cap`, and `check_assist_not_applicable`.
- Build signal is strong because this file exercises HIR, macro expansion, item locator, syntax generation, and snippet integration together.

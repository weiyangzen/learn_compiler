# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_type_alias.rs

## Purpose

This handler implements the `extract_type_alias` refactor assist. It extracts a selected Rust type into a new `type` alias inserted before the containing item or associated item owner, then replaces the selected type with the new alias name.

## Important APIs and Data Structures

- `extract_type_alias(acc, ctx)` is the assist entry point.
- `ast::Type`, `ast::Item`, and `Either<ast::Trait, ast::Impl>` identify the selected type and the item scope where the alias should be inserted.
- `hir::HirDisplay` displays resolved types in source-code form when semantic type resolution is complete.
- `NameGenerator::new_from_scope_non_locals` chooses a non-conflicting alias name, initially based on `Type`.
- `collect_used_generics` walks the selected type and filters generic params from the containing item and associated owner.
- `syntax_helpers::node_ext::walk_ty` recursively visits type syntax for generic-use detection.

## Control Flow

The assist requires a non-empty selection and finds an `ast::Type` at the selected range. It determines whether the containing item belongs to a trait or impl and uses that larger node as the insertion anchor. It resolves the type semantically; if the resolved type has no unknowns, it displays the resolved source-code type in the current module, otherwise it falls back to the selected syntax text.

The edit closure creates the alias name, gathers generic params from the item and optional trait/impl owner, derives only the generics used in the selected type, and replaces the selected type with either `Type` or `Type<...>`. It inserts a `type Type... = ...;` alias before the anchor and annotates the alias name as a snippet tabstop when snippet support is enabled.

## Dependencies

The handler depends on syntax AST construction and editing, HIR type display, generic argument conversion from `AstNodeEdit`, and the IDE name-suggestion helper. It does not perform cross-file edits or import insertion.

## Integration Points

The assist is registered as `AssistId::refactor_extract("extract_type_alias")`. It writes through `builder.add_file_edits(ctx.vfs_file_id(), editor)`. It integrates with snippet-capable clients by adding an annotation on the generated alias name.

## Risks

Generic detection is AST based and can miss cases not handled by `collect_used_generics`, especially more complex const expressions or bounds forms. The resolved type display may normalize aliases or paths differently than the selected syntax, which is useful but can surprise users. In associated contexts, choosing the trait/impl owner as the insertion anchor is important but may still produce aliases in places with subtle visibility or associated-type constraints.

## Test and Build Signals

Tests cover non-empty selection requirements, tuple types, generic function and struct contexts, nested generic args, impl-associated contexts, const generics in array lengths, lifetimes in references and trait bounds, duplicate-name avoidance, and invalid/non-applicable selections. The main validation signal is the ide-assists fixture harness via `check_assist` and `check_assist_not_applicable`.

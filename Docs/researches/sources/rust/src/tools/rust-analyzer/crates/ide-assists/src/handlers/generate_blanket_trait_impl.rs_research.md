# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_blanket_trait_impl.rs

## Purpose

This handler implements the `generate_blanket_trait_impl` generate assist. It creates an `impl Trait for T`-style blanket implementation immediately after a trait definition, filling required methods with `todo!()`-style bodies and copying required associated constants/types.

## Important APIs and Data Structures

- `generate_blanket_trait_impl(acc, ctx)` is the assist entry point.
- `existing_any_impl` rejects traits that already have any implementation in the defining module's impl set.
- `has_sized`, `super_traits_has_sized`, `contained_owned_self_method`, `where_clause_sized`, `apply_sized`, and `exclude_sized` decide whether the generated blanket type parameter needs `?Sized`.
- `this_name` uses `suggest_name::NameGenerator` to avoid conflicts with trait generic params and prefers `I` for iterator-like traits.
- `todo_fn` builds required method bodies from declarations using `crate::utils::expr_fill_default`.
- `cfg_attrs` preserves `#[cfg(...)]` attributes on the generated impl and generated methods.

## Control Flow

The assist finds a trait name at the cursor and casts the parent to `ast::Trait`. It rejects the trait if a HIR impl already exists for it. The edit closure constructs the generated implementor type parameter, copies trait generics as trait arguments, copies trait and method where clauses, filters or appends `Sized`/`?Sized` bounds, and collects required associated items.

Only trait methods without bodies are turned into generated methods with a default fill expression. Associated consts and type aliases are copied as required items. Provided methods with bodies are omitted. The final `impl` is indented to match the trait and inserted after the trait with a blank line.

## Dependencies

The handler depends on HIR for trait lookup, crate edition, supertrait queries, and famous definition lookup for `Sized`. It uses syntax AST construction heavily, plus assist configuration for the default body expression and snippet tabstop support.

## Integration Points

The assist is registered as `AssistId("generate_blanket_trait_impl", AssistKind::Generate, None)`. It adds a snippet tabstop before the generated self type when supported. Generated code is inserted into the same file after the trait definition.

## Risks

The `Sized` decision is subtle: owned `self`, returning bare `Self`, explicit `Sized`/`?Sized`, where clauses, and supertraits all affect whether `?Sized` is legal. Existing-impl detection is intentionally broad and rejects the assist if any impl for the trait exists in the module. Associated items with defaults or complex cfg attributes can be tricky. The generated blanket impl may still require user fixes for associated type/const values.

## Test and Build Signals

Tests cover basic blanket impl generation, iterator naming, `Sized` and `?Sized` cases, supertrait `Sized` inference through minicore, required associated const/type items, indentation in nested modules, cfg attributes, existing impl rejection, and generated body formatting. The fixture harness uses `check_assist` and `check_assist_not_applicable`.

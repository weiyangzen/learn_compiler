# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_delegate_trait.rs

## Purpose

This handler implements the `generate_delegate_trait` grouped generate assist. For a selected struct field, it offers trait implementations that can be delegated from the field type to the enclosing struct, generating forwarding associated items and method bodies.

## Important APIs and Data Structures

- `generate_delegate_trait(acc, ctx)` is the assist entry point.
- `Field` stores the selected field name/index, syntax type, range, edition, and candidate trait sources.
- `Delegee` distinguishes traits available through a type-parameter bound from traits available through an actual impl on the field type.
- `Struct` wraps the enclosing struct AST and name, and drives grouped assist registration.
- `generate_impl` builds the delegated impl for either bound traits or concrete impls.
- Generic helpers include `resolve_name_conflicts`, `remove_instantiated_params`, `generate_args_for_impl`, `transform_impl`, `rename_strukt_args`, and `remove_useless_where_clauses`.
- Associated-item helpers `process_assoc_item`, `const_assoc_item`, `func_assoc_item`, and `ty_assoc_item` build forwarded consts, functions, and type aliases.

## Control Flow

The assist requires code-action grouping, locates the enclosing struct and selected field, resolves the field type, and collects candidate traits. For type parameters, trait bounds become `Delegee::Bound`; for concrete field types, visible trait impls become `Delegee::Impls`.

For each candidate, `Struct::delegate` skips traits whose source contains `Self` type usage, builds a display signature, calls `generate_impl`, and registers a grouped generate action. Bound traits generate an impl from the trait definition and synthesize qualified paths of the form `<FieldType as Trait>`. Concrete impls are more involved: they resolve naming conflicts between struct generics and old impl generics, instantiate old impl params based on the selected field type, transform trait paths and associated items into the target scope, remove now-useless where clauses, and finalize the delegate impl.

Generated associated consts and type aliases reference the qualified field trait path. Generated functions call the qualified trait function, prepending `self.field`, `&self.field`, or `&mut self.field` for methods depending on receiver kind, and otherwise forwarding ordinary parameters.

## Dependencies

The handler depends on HIR trait/impl discovery, visibility checks, source mapping, type-parameter bounds, syntax factories, path transformations, `FxHashMap`/`FxHashSet`, `itertools`, and the local `convert_param_list_to_arg_list` utility.

## Integration Points

Actions are registered under `GroupLabel("Generate delegate trait impls for field `...`")` using `AssistId("generate_delegate_trait", AssistKind::Generate, Some(index))`. The generated impl is inserted as text immediately after the struct. The handler honors crate edition when displaying trait signatures and trait names.

## Risks

This is one of the most complex assist handlers in this subset. Generic substitution and conflict resolution are fragile, especially when old impl generics are partially instantiated by the field type while also appearing in trait arguments. Where-clause removal is syntax-based and can remove predicates when live-generic detection is incomplete. Traits mentioning `Self` are skipped because delegated return/argument `Self` semantics would differ. Macro associated items are not generated. The handler has a FIXME noting that it does not omit traits already implemented by the enclosing struct.

## Test and Build Signals

Tests cover tuple and record fields, empty/incomplete structs and fields, unsafe traits and unsafe methods, struct where clauses, generic field types, generic conflict renaming, type-parameter bound delegation, associated constants/types/functions, receiver forwarding, instantiated generics, macro-call omission, grouping-disabled inapplicability, and traits using `Self` type rejection. The fixture harness uses `check_assist`, `check_assist_not_applicable`, and `check_assist_not_applicable_no_grouping`.

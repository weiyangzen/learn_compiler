# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/utils.rs

## Purpose
This file is the shared utility module for rust-analyzer assists. It exposes syntax editing helpers, trait impl generation entry points, pattern heuristics, reference conversion logic, raw/string literal helpers, token-tree construction, and small selection/range utilities used by many assist implementations.

## Important APIs/data structures
- `unwrap_trivial_block`, `extract_trivial_expression`, `wrap_block`, `wrap_paren`, and `wrap_paren_in_call` normalize AST expressions for rewrites.
- `IgnoreAssocItems` and `DefaultMethods` parameterize `filter_assoc_items`.
- `filter_assoc_items` converts HIR associated items into source `ast::AssocItem`s, filtering doc-hidden items, missing names, default methods, and required methods.
- `add_trait_assoc_items_to_impl` clones trait items into an impl, transforms paths with `PathTransform`, strips docs/attrs, inserts default bodies, and removes associated type bounds.
- `generate_impl*` and `generate_trait_impl*` construct inherent and trait impl ASTs, including generics, where clauses, cfg attrs, and optional bodies.
- `ReferenceConversion` and `ReferenceConversionType` describe getter/type rewrites for `Copy`, `AsRef<str>`, slices, deref-like wrappers, `Option`, and `Result`.
- Miscellaneous utilities include `invert_boolean_expression`, `insert_attributes`, `find_struct_impl`, `convert_param_list_to_arg_list`, `required_hashes`, `string_suffix`, `string_prefix`, `replace_record_field_expr`, `tt_from_syntax`, `cover_let_chain`, `cover_edit_range`, `is_selected`, `is_body_const`, and `is_never_block`.

## Control flow
Most helpers are direct AST transforms. The heavier flows are:
- Trait item insertion: HIR items are filtered, mapped back to syntax, optionally prettified from macro expansion, path-transformed into the target impl scope, stripped of docs/attrs, completed with placeholder bodies, indented, and returned for caller insertion.
- Impl generation: ADT generic params are split into lifetimes and type/const params, defaults are removed, transitive trait bounds may be added, associated type bounds are collected from ADT fields, then `SyntaxFactory` builds the final impl.
- Reference conversion: `convert_reference_type` tries handlers in priority order, stopping at the first conversion strategy that type checks against `Copy`, `AsRef`, deref, `Option`, or `Result`.
- Const-body detection walks expressions preorder and rejects control-flow constructs or non-const calls/methods.

## Dependencies
The module depends on HIR semantic APIs (`hir`, `Semantics`, `HirDatabase`, `ExpandDatabase`), IDE database helpers (`RootDatabase`, `FamousDefs`, `PathTransform`, syntax helpers), and `syntax` AST/editing APIs including `SyntaxFactory`, `SyntaxEditor`, `AstNodeEdit`, and token/range types. It reexports `gen_trait_fn_body` and exposes the sibling `ref_field_expr` module.

## Integration points
Assist implementations call this module when generating impls, adding missing members, simplifying blocks, inverting conditions, computing edit ranges, creating macro token trees, replacing record field expressions, or deciding default expression fills from `AssistConfig`. The generated AST nodes are meant to be passed into `SourceChangeBuilder` or `SyntaxEditor` by the assist that owns the user-visible edit.

## Risks
Path transformation from macro-expanded associated items is explicitly imperfect for nested macros. `find_struct_impl` is syntax driven and can miss semantically equivalent generic impls. Reference conversion is heuristic and prioritizes string rendering because constructing HIR types is noted as cumbersome. `trimmed_text_range` walks byte-sized `TextSize` increments through whitespace and must remain aligned with syntax token offsets. `tt_from_syntax` assumes balanced valid syntax and will panic on structurally invalid delimiter nesting.

## Test/build signals
Inline unit tests cover `required_hashes`, `string_suffix`, and `string_prefix`. Most behavioral confidence for this shared module comes from downstream assist tests that exercise generated impls, member insertion, boolean inversion, and edit range handling. The file is part of the `ide-assists` crate and depends on the rust-analyzer workspace HIR/syntax crates compiling together.

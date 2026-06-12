# Research: sources/rust/compiler/rustc_hir/src/target.rs

## Purpose
Defines the compiler's normalized target taxonomy for attributes and diagnostics, plus conversions from AST, HIR, and definition kinds into those targets.

## Important APIs/Data Structures
- `GenericParamKind::{Type,Lifetime,Const}` classifies generic parameters.
- `MethodKind::{Trait { body }, TraitImpl, Inherent}` distinguishes method contexts.
- `Target` enumerates items, fields, expressions, associated items, generic params, macro calls, crates, and delegation forms.
- `Target::is_associated_item`, `from_item`, `from_def_kind`, `from_ast_item`, `from_foreign_item_kind`, `from_trait_item`, `from_foreign_item`, `from_generic_param`, `from_assoc_item_kind`, `from_expr`, `name`, and `plural_name` provide conversions and display strings.

## Control Flow
The file is mostly match-based conversion logic. AST and HIR item kinds map to `Target` variants; associated item conversion uses context to choose `MethodKind`; expression conversion treats closures and generators specially and unwraps parentheses recursively. `Display` delegates to `Target::name`.

## Dependencies
Uses AST item and associated item enums from `rustc_ast`, HIR item types from `crate::hir`, `DefKind`, and `StableHash`. Diagnostic formatting integrates through `into_diag_arg_using_display`.

## Integration Points
Attribute checking, lang-item checking, and diagnostics use `Target` to decide where attributes are legal and how to describe illegal placements. `lang_items.rs` stores expected `Target`s for every lang item.

## Risks
`from_def_kind` panics for unsupported `DefKind`s and is documented as limited to item IDs. New AST/HIR variants must be added consistently to avoid incorrect attribute diagnostics. Display strings are user-facing, so wording changes can affect diagnostics tests.

## Test/Build Signals
No direct tests. Attribute target UI tests and diagnostics snapshots are the main coverage.

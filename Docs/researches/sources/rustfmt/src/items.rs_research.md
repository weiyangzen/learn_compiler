# Research: sources/rustfmt/src/items.rs

## Purpose

`items.rs` formats Rust items and item-like AST nodes: locals, functions, foreign modules, impls, traits, trait aliases, structs, unions, enum variants, fields, type aliases, constants/statics, parameters, where clauses, inline modules, extern crates, and item attributes. It is one of rustfmt's main AST-formatting hubs and coordinates item headers, bodies, generics, comments, list layout, and visitor integration.

## Important APIs/data structures

- `Rewrite for ast::Local` formats `let` statements, typed patterns, initializers, `let else`, attributes, comments, and trailing semicolons.
- `FnSig<'a>` normalizes function signature pieces across free functions, methods, foreign functions, const/default/safe/async/coroutine/extern modifiers, visibility, generics, and declarations.
- `FmtVisitor` extension methods format foreign modules/items, function headers before blocks, required trait functions, single-line functions, statics, structs, enums, enum variants, and impl items.
- `format_impl`, `format_trait`, `format_trait_alias`, `format_struct_struct`, `format_tuple_struct`, `format_unit_struct`, and `rewrite_type_alias` are major entry points for item kinds.
- `StructParts<'a>` packages common data for structs, unions, and enum variants.
- `TraitAliasBounds<'a>`, `TyAliasRewriteInfo`, and `OpaqueType` help rewrite trait aliases, type aliases, and `impl Trait` opaque aliases.
- `StaticParts<'a>` packages const/static-like items from item, trait item, and impl item contexts.
- `Rewrite for ast::FnRetTy`, `Rewrite for ast::Param`, `Rewrite for ast::FieldDef`, and `Rewrite for ast::ForeignItem` implement reusable formatting for common item components.
- `ItemVisitorKind` distinguishes top-level, associated trait, associated impl, and foreign type-alias contexts.
- `FnBraceStyle`, `WhereClauseSpace`, `WhereClauseOption`, and `BracePos` carry layout policy for function braces, where clauses, and generics.
- Public helpers include `rewrite_mod`, `rewrite_extern_crate`, `is_mod_decl`, `is_use_item`, and `is_extern_crate`.

## Control flow

Local formatting starts with skip and unsupported-super checks, rewrites attributes and patterns, appends optional type annotations and initializer markers, delegates RHS layout to expression assignment helpers, then handles `let else` by deciding whether `else` can share a line with the initializer and whether the divergent block can fit on one line.

Item visitor methods dispatch by AST kind and push rewrites into `FmtVisitor` buffers. Foreign modules are converted to an `Item` wrapper, braces are emitted, nested foreign items are visited, and missing comments are formatted before closing braces. Impl items can optionally be reordered by kind and identifier before being emitted with blank lines between dissimilar categories.

Functions are formatted through `rewrite_fn_base`: build qualifiers and `fn` name/generics, compute parameter budgets, itemize and write parameters, decide block versus visual parameter layout, rewrite return type and comments, rewrite where clauses, and return whether the brace must move to the next line. Callers then attach semicolons, braces, or bodies depending on context.

Structs and enum variants share `StructParts`. Unit structs append generics and `;`; tuple structs use parenthesized overflow formatting and trailing where clauses; field structs format headers/generics/braces, use `rewrite_with_alignment` for fields, and choose one-line or multiline bodies. Empty structs/tuples preserve comments inside delimiters.

Impls and traits format headers, generics, trait refs, self types, bounds, where clauses, comments before braces, and bodies through nested visitors. Type aliases and trait aliases split bounds, before/after where clauses, RHS assignment layout, opaque `impl Trait` formatting, defaultness, and semicolon emission.

Where-clause formatting has separate block-indent RFC-style and visual-style paths. Both itemize predicates, rewrite comments around `where`, choose trailing comma policy, and decide single-line versus vertical layout from config and budgets.

## Dependencies

This file depends heavily on rustc AST/visitor/span types, `regex` for extern-crate whitespace cleanup, and `tracing` for debug logs. Internal dependencies include attributes, comments and missing-comment recovery, list tactics, expression RHS formatting, macro formatting, overflow helpers, rewrite errors/results, shape/indent calculations, source-map span utilities, statement formatting, opaque-type detection, utility formatting functions, vertical alignment, and `FmtVisitor`.

## Integration points

`FmtVisitor` calls these routines while traversing parsed modules. `macros.rs` reuses `Rewrite for ast::Item` and item formatting when macro arguments are items. `lists.rs` underpins enum variants, parameters, where predicates, and list-like item bodies. `matches.rs` and expression modules share RHS, block, and comment helpers used here. Config options such as brace style, indent style, style edition, single-line item settings, trailing commas, alignment thresholds, type-colon spacing, where-single-line, reorder-impl-items, and force-explicit-ABI directly shape output.

## Risks

- This module contains many span-derived comment recovery paths; incorrect spans can drop, duplicate, or misplace comments.
- Function signature formatting is budget-sensitive and edition-sensitive, especially around empty parameter lists, multiline returns, comments after returns, and where clauses.
- Impl item reordering changes output order by configuration and must preserve comments and macro calls correctly.
- Type alias handling has special opaque-type workarounds and separate before/after where-clause paths that can diverge.
- Several cases deliberately bail or preserve snippets, including unsupported `super let`, struct field defaults, comments between trait bounds, skipped attrs, and some static generics.
- Empty item single-line decisions depend on both comments and width; a missed comment check can collapse meaningful layout.
- The file is tightly coupled to evolving rustc AST variants such as const/type const, delegation, explicit self forms, and style editions.

## Test/build signals

There are no local tests in this file. Signals are broad rustfmt item-formatting tests: functions, params, return types, where clauses, impls, traits, type aliases, associated items, statics/consts, structs/unions/enums, field alignment, let-else, comments, attributes, extern blocks, macro items, and style-edition changes. Build health is especially sensitive to rustc AST and visitor API changes.

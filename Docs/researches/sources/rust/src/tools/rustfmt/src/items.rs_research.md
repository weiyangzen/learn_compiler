# Research: sources/rust/src/tools/rustfmt/src/items.rs

## Purpose

`items.rs` formats Rust items and item-adjacent syntax for rustfmt: local `let` statements, functions and parameters, structs, enum variants, traits, impl blocks, type aliases, constants/statics, foreign items, inline modules, and extern crate declarations. It is the main item-level bridge between the AST visitor (`FmtVisitor`) and lower-level rewrite utilities, combining AST-derived strings with source-span comment recovery so that declarations can be rebuilt without silently dropping comments.

## Important APIs and Data Structures

- `impl Rewrite for ast::Local` formats `let` statements, typed patterns, initializers, and `let ... else` blocks.
- `FnSig` normalizes function signature metadata from free functions and methods, and `rewrite_fn_base` emits the reusable function signature core.
- `StructParts` abstracts struct, union, and enum-variant struct formatting before dispatching to unit, tuple, or braced struct formatting.
- `StaticParts` abstracts const/static formatting across item, trait item, and impl item contexts.
- `ItemVisitorKind` lets type-alias rewriting vary between top-level, trait, impl, and foreign contexts.
- `WhereClauseOption` and `WhereClauseSpace` parameterize comma suppression, snuggling, and single-line eligibility for where clauses.
- Public crate-internal entry points include `format_impl`, `format_trait`, `format_trait_alias`, `format_struct_struct`, `rewrite_type_alias`, `rewrite_struct_field`, `rewrite_mod`, `rewrite_extern_crate`, `is_mod_decl`, `is_use_item`, and `is_extern_crate`.

## Control Flow

Formatting generally starts from `FmtVisitor` methods or `Rewrite` impls. The file builds a declaration header, computes `Shape` budgets, rewrites nested AST components, and then stitches missing comments back in with helpers such as `combine_strs_with_missing_comments`, `rewrite_missing_comment`, and `recover_missing_comment_in_span`.

Local bindings are formatted by `ast::Local::rewrite_result`: attributes are rewritten first, the pattern and optional type are budgeted, initializers are passed to assignment RHS helpers, and `let ... else` decides whether the `else` keyword and divergent block may remain on one line. Functions flow through `rewrite_fn_base`: prefix keywords come from `FnSig::to_str`, generics are emitted, parameter layout is selected through `rewrite_params`, return types are re-laid out when necessary, and where clauses are appended before the caller decides brace placement or semicolon handling.

Aggregate declarations follow their AST shape. `format_struct` dispatches to unit, tuple, or braced formatting; enum variants are itemized and written through `lists.rs`; `format_impl` and `format_trait` build headers, rewrite where clauses, and then invoke a nested `FmtVisitor` for body items. Type aliases route through `rewrite_type_alias` and `rewrite_ty`, with special handling for opaque `impl Trait` aliases. Foreign items use the same signature, static, type-alias, and macro paths where possible.

## Dependencies

This file depends heavily on rustc AST/span types (`rustc_ast::ast`, `rustc_ast::visit`, `rustc_span`) and rustfmt internal modules:

- `expr` for RHS assignment, block, and `let else` formatting.
- `lists` for enum variants, params, fields, and where predicates.
- `macros` for macro item formatting.
- `overflow` for parenthesized and angle-bracket wrapping.
- `rewrite`, `shape`, `source_map`, `spanned`, `utils`, `vertical`, and `visitor` for core formatting infrastructure.
- `comment` and `attr` for attribute/comment preservation.
- `types::opaque_ty` for type-alias `impl Trait` detection.

## Integration Points

`FmtVisitor` calls this file when it visits structs, enums, impls, traits, foreign modules, statics, functions, and associated items. The generated strings are pushed back through visitor span-aware methods such as `push_rewrite`. The file also integrates with `lists.rs` for shared list formatting, with `macros.rs` for macro calls inside foreign items or items, and with `lib.rs` indirectly through macro-definition body formatting that reuses crate-level snippet formatting.

Configuration values drive nearly every decision: `BraceStyle`, `IndentStyle`, `StyleEdition`, trailing comma policy, single-line thresholds, alignment thresholds, where-clause style, parameter layout, and item-reordering settings. Source-map helpers define exact spans for missing comments, delimiters, braces, and separators.

## Risks

The main behavioral risks are comment loss, incorrect span boundaries, and width miscalculation. Many paths intentionally recover comments from gaps between AST spans, so wrong `lo`/`hi` positions can either duplicate comments or omit them. Function signatures and where clauses are especially sensitive because parameter layout, return type indentation, comments, and brace style interact.

This checked-out copy also shows local compile-risk artifacts in `items.rs`, including duplicated fragments around coroutine formatting, trait empty-where handling, and parameter comment binding. If those fragments are present in the active build, they are syntax/semantic hazards separate from the intended rustfmt design.

## Test and Build Signals

Useful signals are rustfmt UI tests covering function signatures, where clauses, enum variants, struct fields, `let else`, const/static declarations, extern blocks, trait aliases, and impl item ordering. Build signals should include compiling `rustfmt` itself, because small syntax defects in this file will fail early. Regression tests should emphasize comments between spans, style-edition changes, `IndentStyle::Block` versus `Visual`, and max-width edge cases.

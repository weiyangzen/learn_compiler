# Research: sources/rust/compiler/rustc_lint/src/unused.rs

## Purpose

This file implements several unused-code/style lints: path statements with no effect, unnecessary parentheses, unnecessary braces, unnecessary import braces, and unnecessary `Box::new` allocations immediately borrowed as references. It also declares the `unused::must_use` submodule.

## Important APIs and Data Structures

- `PATH_STATEMENTS`, `UNUSED_PARENS`, `UNUSED_BRACES`, `UNUSED_IMPORT_BRACES`, `UNUSED_ALLOCATION`: lint declarations.
- Passes: `PathStatements`, `UnusedParens`, `UnusedBraces`, `UnusedImportBraces`, and `UnusedAllocation`.
- `UnusedDelimsCtx`: context enum used to describe where delimiters appear.
- `UnusedDelimLint`: shared trait implementing most delimiter traversal and emission logic for parentheses and braces.
- `UnusedParens`: stateful early pass tracking self-type parentheses, cast-before-`<` exceptions, and no-bounds type positions.
- `NoBoundsException`: records when parentheses around trait-object/impl-trait types are required in `TypeNoBounds` positions.

## Control Flow

`PathStatements::check_stmt` runs late, filters semicolon statements containing a path expression, and emits either a no-effect diagnostic or a drop-oriented diagnostic if the path's type needs drop.

The delimiter lints run early over AST. `UnusedDelimLint::check_expr`, `check_stmt`, and `check_item` identify expression positions where delimiters are often redundant, then call each concrete implementation's `check_unused_delims_expr`. The shared `is_expr_delims_necessary` helper preserves delimiters when removal would change parsing, interact badly with `let else`, raw borrow syntax, ranges, struct literals before blocks, break/return/yield/yeet, or macro-sensitive expression forms. `emit_unused_delims_expr` computes delimiter spans and space-preserving suggestions.

`UnusedParens` lints parentheses in expressions, patterns, types, trait bounds, where predicates, function arguments, match arms, and array lengths, while preserving ambiguity-sensitive cases such as ranges in patterns, guard patterns, `mut` binding changes, cast followed by `<`, edition 2015 trait-object ambiguity, and no-bounds positions.

`UnusedBraces` applies the shared expression traversal to single-expression default blocks, but skips unsafe/labeled/multiline/attribute/macro blocks, closure bodies, non-literal anonymous consts, and pattern-matching contexts where braces can affect moves/borrows.

`UnusedImportBraces` recursively checks use trees and emits when a nested import contains exactly one non-`self` item or glob.

`UnusedAllocation::check_expr` recognizes `Box::new(_)`, then inspects type adjustments. If the box allocation is immediately autoref-borrowed into `&T` or `&mut T` rather than `&Box<T>`, it emits immutable or mutable allocation diagnostics.

## Dependencies

The file depends on AST classification/parser helpers for precedence and struct-literal ambiguity, early lint AST traversal, late lint HIR/type adjustments, source-map span/snippet APIs, `FxHashMap` for type-context state, and diagnostic payloads in `crate::lints`. The allocation lint depends on the `box_new` diagnostic item and type adjustment structures.

## Integration Points

The delimiter passes run before type checking and therefore operate on AST syntax and spans. `PathStatements` and `UnusedAllocation` run late because they require type/drop/adjustment information. `pub mod must_use` exposes the separate result-use lint implementation from `unused/must_use.rs`.

## Risks

Delimiter suggestions are highly parser- and span-sensitive. The file contains explicit FIXME notes around macro expansion false positives/negatives and const generic/path limitations. Early lints must preserve semantics for pattern matching, `let else`, trait-object syntax, and edition-specific parsing. Allocation detection is limited to `Box::new` diagnostic item calls and may miss equivalent constructors; it must avoid warning when a `&Box<T>` is actually required.

## Test/Build Signals

Tests should cover path statements for drop and no-drop types, delimiter removal in expressions/patterns/types/imports, macro and attribute suppression, edition 2015 trait object cases, `let else`, raw borrows, cast-before-`<`, anonymous consts, multiline match arms, nested use trees, and borrowed `Box::new` allocations. Build signals include changes to AST/HIR node shapes, parser classification helpers, adjustment APIs, or diagnostic item names.

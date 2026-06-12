# Research: sources/rustfmt/src/types.rs

## Purpose
This module formats Rust type-related syntax: paths, qualified paths, generic arguments, associated item constraints, function pointer/function trait argument lists, where predicates, lifetimes and bounds, and anonymous const arguments. It is a core part of rustfmt's AST-to-text rewrite layer for type positions.

## Important APIs/Data Structures
- `PathContext` distinguishes expression, type, and import path formatting, especially around leading `::` and turbofish separators.
- `rewrite_path`, `rewrite_path_segments`, and `rewrite_segment` format `ast::Path` and `ast::PathSegment` values while tracking span positions for comments and generic parameters.
- `SegmentParam` normalizes generic arguments and associated constraints into a `Rewrite + Spanned` item stream for angle-bracket formatting.
- `Rewrite` implementations for `ast::PreciseCapturingArg`, `ast::AssocItemConstraint`, `ast::AssocItemConstraintKind`, `ast::WherePredicate`, `ast::GenericArg`, and `ast::AnonConst` define reusable formatting entry points.
- `format_function_type`, `rewrite_generic_args`, `rewrite_bounded_lifetime`, and `get_tactics` handle list layout, return types, variadics, and vertical/horizontal decisions.

## Control Flow
Path formatting starts with optional qself handling, builds the textual prefix, then iterates segments while shrinking or offsetting `Shape` budgets. Generic arguments are converted into rewriteable list items and routed to angle-bracket or parenthesized function-type formatting. Where predicates format attributes first, then rewrite the predicate kind and combine missing comments before deciding inline vs newline attribute placement.

## Dependencies
The module depends on rustc AST/span types, rustfmt's `RewriteContext`, `Shape`, list formatting utilities, expression formatting, overflow handling, pattern/range helpers, macro rewriting, pair rewriting, comment preservation, source-map span utilities, and config options such as `IndentStyle`, `StyleEdition`, and `TypeDensity`.

## Integration Points
Other formatter modules call these functions whenever they need type/path rendering, including item signatures, generics, bounds, expressions with paths, imports, and associated constraints. The module's output feeds list writers and comment combiners, so it affects many user-visible formatting decisions.

## Risks
Span arithmetic is delicate: incorrect `span_lo` updates can drop comments or duplicate separators. Path context mistakes can emit or omit turbofish `::`. Width-budget calculations can return rewrite errors that force fallback behavior. Type-density and indent-style options introduce multiple layout branches that require fixture coverage.

## Test/Build Signals
Signals come from rustfmt source/target fixtures covering associated type bounds, wrapping, binary paths, impls, generics, where clauses, and parser-valid type syntax. Build failures would show API drift with rustc AST variants; formatting regressions appear as fixture diffs or changed rewrite-error behavior.

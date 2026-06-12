# Research: sources/rust/src/tools/rustfmt/src/types.rs

## Purpose
Implements rustfmt rewriting for Rust type syntax, generic arguments, bounds, where predicates, paths, function pointer types, associated item constraints, lifetimes, and type patterns.

## Important APIs/Data Structures
Important APIs and structures include `PathContext`, `rewrite_path`, `rewrite_path_segments`, `SegmentParam`, `rewrite_segment`, `format_function_type`, `rewrite_generic_args`, `rewrite_bounded_lifetime`, `rewrite_fn_ptr`, `join_bounds`, and many `impl Rewrite for rustc_ast::ast::*` blocks such as `Ty`, `GenericParam`, `GenericBound`, `WherePredicate`, `TraitRef`, and `AssocItemConstraint`.

## Control Flow
Formatting generally starts from a `Rewrite` implementation, computes available `Shape`, rewrites child AST nodes recursively, then delegates list wrapping to `overflow`, `lists`, or `pairs`. Path formatting walks segments and generic args while tracking spans. Type formatting dispatches by `TyKind`, preserving comments and macro context where needed. Bound joining chooses horizontal or multiline layout based on width, item order, and style edition.

## Dependencies
Depends heavily on `rustc_ast`, `rustc_span`, `RewriteContext`, `Shape`, list formatting, expression rewriting, pattern rewriting, comment preservation, config options such as `TypeDensity`, `IndentStyle`, and `StyleEdition`, and span utilities.

## Integration Points
This file is called by item, expression, pattern, trait, impl, and visitor formatting whenever a type-like AST node appears. It is one of the core formatting surfaces for generics, trait bounds, return types, function pointers, and newer type syntax.

## Risks
Risks include span hacks around path segments, comment loss in awkward type positions, width underflow, behavior differences between style editions, macro-call separator preservation, and regressions for new AST variants. Because it touches many `Rewrite` impls, small changes can affect broad formatting output.

## Test/Build Signals
Signals come from rustfmt source/target fixtures covering types, generics, associated type bounds, function pointers, and style-edition tests. Compile success is also important because `rustc_ast` variants evolve with the compiler.

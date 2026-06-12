# Research: sources/rust/compiler/rustc_parse/src/parser/path.rs

## Purpose

`path.rs` implements parsing for Rust paths, qualified paths, path segments, generic arguments, associated item constraints, const generic arguments, and path-specific diagnostics. It centralizes the context-sensitive differences between expression, pattern, type, and module paths.

## Important APIs and Data Structures

- `PathStyle` selects grammar behavior: `Expr`, `Pat`, `Type`, or `Mod`; `has_generic_ambiguity` marks expression and pattern contexts as requiring disambiguation care.
- Main parser methods are `parse_qpath`, `parse_path`, `parse_path_inner`, `parse_path_segments`, `parse_path_segment`, and `parse_path_segment_ident`.
- Generic argument methods include `parse_angle_args_with_leading_angle_bracket_recovery`, `parse_angle_args`, `parse_angle_arg`, `parse_generic_arg`, `parse_assoc_equality_term`, `parse_const_arg`, `parse_unambiguous_unbraced_const_arg`, and `expr_is_valid_const_arg`.
- Outputs are `ast::Path`, `PathSegment`, `QSelf`, `GenericArgs`, `AngleBracketedArgs`, `ParenthesizedArgs`, `AngleBracketedArg`, `GenericArg`, `AssocItemConstraint`, `AssocItemConstraintKind`, and `AnonConst`.
- Recovery helpers handle single/triple colons, leading `::` before calls or tuple patterns, extra leading angle brackets, named or C-variadic parameters inside function-style path arguments, attributes on generic args, missing equality terms, and unbraced const arguments.

## Control Flow

`parse_path` delegates to `parse_path_inner`, which first accepts interpolated `path` or path-shaped `ty` metavariables, then consumes an optional root `::` and loops through `parse_path_segments`. Each segment starts with `parse_path_segment_ident`, then optionally parses arguments if the style allows them and the token sequence indicates `<...>`, `::<...>`, `(...)`, or `::(...)`.

For angle-bracketed arguments, `parse_path_segment` eats `<`, calls `parse_angle_args_with_leading_angle_bracket_recovery`, expects a closing `>`, and builds `AngleBracketedArgs`. Parenthesized forms parse function-like type parameters through `parse_param_general`, reject names/attributes/C variadics, parse a return type, and produce `ParenthesizedArgs`. Return type notation `(..)` is recognized separately and feature-gated.

`parse_angle_args` loops `parse_angle_arg` until no argument remains or the list terminates. `parse_angle_arg` first parses a lifetime, type, or const generic via `parse_generic_arg`; if followed by `:` or `=`, it reinterprets an identifier-like type argument as an associated item constraint. Equality terms accept either a type or a const value and reject lifetimes with a targeted diagnostic.

`parse_qpath` assumes `<` was already consumed, parses the self type, optional `as Trait` prefix, closing `>`, required `::` projection separator unless import-coupler syntax applies, and then parses the projection path segments. It returns both `QSelf` and the assembled `Path`.

## Dependencies

This file depends on `rustc_ast` token, path, generic, type, expression, and block structures; `rustc_errors` diagnostics; `rustc_span` spans and symbols; `thin_vec`; tracing debug hooks; type parser controls from `super::ty`; parser core types `Parser`, `Restrictions`, and `TokenType`; pattern and type AST variants for recovery inspection; and diagnostics from `crate::errors`.

## Integration Points

Expression, pattern, type, item, import, visibility, and attribute parsers call this file with the appropriate `PathStyle`. `pat.rs` uses `PathStyle::Pat` for path patterns, tuple/struct variant patterns, and range bounds. Type parsing uses `PathStyle::Type` for unambiguous generic paths and qualified paths. Statement parsing uses `PathStyle::Expr` when a statement starts with a path and may become a macro call or expression. The `TokenType` integration populates expected-token sets for better diagnostics when `<`, `(`, `::`, `:`, or `=` are missing or ambiguous.

## Risks

Path parsing is one of the most ambiguity-sensitive parser areas. In expression and pattern contexts, generic `<...>` can be confused with comparison or shift syntax, so disambiguator and trailing-angle recovery must stay precise. `unmatched_angle_bracket_count` and `angle_bracket_nesting` are parser-global state; incorrect updates can cause incorrect recovery or quadratic behavior in malformed nested generics. Const generic recovery deliberately reparses snapshots as expressions, which risks consuming too much input or producing misleading brace suggestions. `PathStyle::Mod` strips generic arguments after emitting diagnostics, so changes there can affect macro-expanded attributes and imports.

## Test and Build Signals

Signals include unit tests such as `bad_path_expr_1`, `parse_use`, `parse_extern_crate`, and `parse_exprs` in `tests.rs`, plus UI parser tests for turbofish, qualified paths, const generics, associated type constraints, and malformed colons/angle brackets. Build success should include no regressions in generic argument AST shape, feature gates for return type notation and associated const equality, and expected-token diagnostic text that depends on `TokenType` registration.

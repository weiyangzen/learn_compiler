# Research: sources/rust/compiler/rustc_parse/src/parser/pat.rs

## Purpose

`pat.rs` implements Rust pattern parsing as methods on `Parser`. It covers normal patterns, `pat` and `pat_param` macro fragments, top-level or-pattern and guard-pattern variants from RFC 3637, pattern/type boundary parsing for locals and parameters, range patterns, tuple/slice/struct/tuple-struct patterns, binding modes, pattern macros, and extensive diagnostic recovery for common mistakes.

## Important APIs and Data Structures

- Public parser entry points include `parse_pat_allow_top_guard`, `parse_pat_no_top_alt`, `parse_pat_no_top_guard`, `parse_pat_before_ty`, and `parse_fn_param_pat_colon`.
- Diagnostic/context enums include `Expected`, `RecoverComma`, `RecoverColon`, `CommaRecoveryMode`, `PatternLocation`, and private `EatOrResult`.
- AST outputs are `rustc_ast::Pat` and `PatKind` variants such as `Or`, `Guard`, `Ref`, `Tuple`, `Slice`, `Rest`, `Never`, `Wild`, `Ident`, `Path`, `Struct`, `TupleStruct`, `Range`, `Expr`, `Box`, `MacCall`, and `Deref`.
- Helpers build and mutate patterns through `mk_pat`, `mk_pat_ident`, `make_all_value_bindings_mutable`, and `PatVisitor`/`MutVisitor` walks.
- Recovery helpers include `eat_or_separator`, `recover_trailing_vert`, `maybe_recover_trailing_expr`, `recover_intersection_pat`, `ban_pat_range_if_ambiguous`, `recover_dotdotdot_rest_pat`, `recover_additional_muts`, `recover_bad_dot_dot`, and struct-pattern modifier recovery.

## Control Flow

Pattern parsing starts with one of three grammar entry points. `parse_pat_allow_top_guard` parses a no-top-guard pattern and optionally consumes `if guard`, gating `guard_patterns`. `parse_pat_no_top_guard` permits top-level alternatives and delegates to `parse_pat_no_top_guard_inner`, which accepts leading `|`, parses the first no-top-alt pattern, loops over `|` separators, recovers `||` and trailing bars, and returns `PatKind::Or` when needed. `parse_pat_no_top_alt` calls `parse_pat_with_range_pat(true, ...)`.

`parse_pat_with_range_pat` is the central dispatcher. It first handles interpolated macro nonterminals, stray `let`, references, tuples/parens, slices, rest patterns, range-to forms, never/wild patterns, `mut` and `ref` bindings, `box`, inline const patterns, builtins, identifiers, path-start patterns, lifetimes recovered as char literals, and literals. It then applies qualified-path recovery, `@` intersection recovery, and ambiguity checks for ranges in contexts that disallow them.

Path-like patterns call into `path.rs` through `parse_qpath(PathStyle::Pat)` or `parse_path(PathStyle::Pat)`, then branch into pattern macros, range patterns, struct patterns, tuple-struct patterns, or plain paths. Struct patterns enter `parse_pat_fields`, which loops field-by-field, enforces commas, handles `..`, `...`, and `_` rest forms, collects field tokens, and parses each `PatField` as either `field: pat` or shorthand binding syntax.

Range parsing is split between separator recognition (`parse_range_end`), start-bound assembly (`parse_pat_range_begin_with`), range-to parsing (`parse_pat_range_to`), and end-bound parsing (`parse_pat_range_end`). End bounds are intentionally limited to inline const, paths, or literals, with recovery for parenthesized bounds and trailing expressions.

## Dependencies

This file depends heavily on `rustc_ast` pattern, expression, statement, token, visitor, and mutation APIs; `rustc_errors` diagnostics and stashing; `rustc_span` symbols/spans; `rustc_ast_pretty::pprust` for diagnostic rendering; `thin_vec`; parser-local types from `super` such as `Parser`, `PathStyle`, `Restrictions`, `Trailing`, `ForceCollect`, and token collection controls; expression helpers such as `DestructuredFloat` and `could_be_unclosed_char_literal`; and many parser diagnostic structs from `crate::errors`.

## Integration Points

`stmt.rs` uses `parse_pat_before_ty` and `maybe_augment_stashed_expr_in_pats_with_suggestions` for `let` statements and statement-aware pattern diagnostics. Function and type parsing use `parse_fn_param_pat_colon` and `parse_pat_no_top_alt` for parameter patterns. `path.rs` is used for path and qualified-path parsing inside patterns. Macro parsing integrates through `eat_metavar_pat`, `PatParam`/`PatWithOr` fragment handling, and pattern macro invocations. Feature gates are recorded through `psess.gated_spans` for guard patterns, never patterns, box patterns, mut-ref bindings, more qualified paths, and builtin pattern forms.

## Risks

The main risk is grammar ambiguity: paths versus identifiers, patterns versus expressions, range bounds versus rest patterns, top-level or-patterns versus parameter syntax, and `:` as either a type annotation or a mistyped path separator. Recovery is intentionally stateful and span-sensitive; changes can create duplicate diagnostics, incorrect rustfix suggestions, or parser-state corruption after snapshots. The `maybe_recover_trailing_expr` stashing path is coupled to later statement traversal, so changing pattern spans can affect downstream suggestions. Struct pattern rest handling must preserve enough recovered AST shape to avoid later "missing fields" cascades.

## Test and Build Signals

Useful signals are successful `rustc_parse` unit tests, UI parser tests for patterns/ranges/or-patterns/let statements, and rustfix applicability tests for emitted suggestions. Existing parser tests in `tests.rs` include `span_of_self_arg_pat_idents_are_correct`, which indirectly checks pattern identifier spans. Build signals include no regressions in feature-gate diagnostics, macro fragment parsing, `let`/function parameter parsing, and AST validation expectations for range and box/never/guard pattern gates.

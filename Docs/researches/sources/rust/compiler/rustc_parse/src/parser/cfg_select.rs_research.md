# Research: sources/rust/compiler/rustc_parse/src/parser/cfg_select.rs

## Purpose

This file provides specialized parsing helpers for `cfg_select!` branch bodies and branch-attribute recovery. It can parse either a braced token tree or an expression into a `TokenStream`, and it gathers spans of disallowed attributes/doc comments before cfg-select branches for diagnostics.

## Important APIs and Data Structures

- `CfgSelectBranchAttrSpans` stores separate vectors for normal attribute spans and doc-comment spans.
- `Parser::parse_delimited_token_tree()` parses a branch body as either `{ ... }` with braces stripped or an expression with a trailing comma handled.
- `Parser::parse_cfg_select_branch_outer_attrs()` parses outer attributes before a branch and returns categorized spans for recovery diagnostics.

## Control Flow

`parse_delimited_token_tree` first checks for an opening brace. If found, it calls `parse_token_tree`, extracts the inner token stream from the delimited token tree, optionally consumes a following comma, and returns the stripped stream. If there is no brace, it parses an expression with forced token collection and statement-expression restrictions, then decides how to handle the comma. Incomplete expressions that are not followed by `}` or EOF require a comma; complete expressions may consume an optional comma. The expression is converted back into a token stream with `TokenStream::from_ast`.

`parse_cfg_select_branch_outer_attrs` calls `parse_outer_attributes`. If none are present it returns `None`. Otherwise it takes the attributes for recovery, then separates normal attributes from doc comments. Inner doc comments that were already diagnosed and recovered as outer doc-comment attributes are ignored by checking the original snippet prefix `//!` or `/*!`; other doc comments are collected as doc-comment spans.

## Dependencies

- `rustc_ast::tokenstream::{TokenStream, TokenTree}` represents parsed token trees.
- `rustc_ast::util::classify::expr_is_complete` determines whether a parsed expression needs a required comma.
- `rustc_ast::{AttrKind, token}` distinguishes normal attributes, doc comments, braces, commas, EOF, and close braces.
- Parser helpers include `AttrWrapper`, `ForceCollect`, `Restrictions`, `Trailing`, and `UsePreAttrPos`.
- `crate::exp` supplies expected-token helpers.

## Integration Points

The body parser is a cfg-select-specific adapter between parser expressions/braced token trees and `TokenStream` output. It uses `collect_tokens(ForceCollect::Yes)` so expression branches preserve tokens. The attribute recovery path relies on `attr.rs` to parse and diagnose misplaced inner doc comments, and on `AttrWrapper::take_for_recovery` from `attr_wrapper.rs` because these attributes are intentionally not attached to an AST node.

## Risks

- Expression completeness and comma handling are heuristic-sensitive; requiring or skipping a comma at the wrong time can shift branch boundaries.
- `take_for_recovery` expects a diagnostic path. If callers do not emit a user-facing error after receiving spans, delayed-bug diagnostics may be triggered.
- The doc-comment filtering depends on `span_to_snippet` and source text prefixes. Macro-generated or unavailable snippets can affect categorization.
- `TokenStream::from_ast(&expr)` reconstructs tokens from the parsed expression, which may not be identical to original source in all recovery cases.

## Test and Build Signals

There are no inline tests. Useful tests should cover braced branches with and without trailing commas, expression branches with required and optional commas, incomplete expressions, outer attributes before branches, outer doc comments before branches, and already-diagnosed inner doc comments that should not be reported twice.

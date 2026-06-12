# Research: sources/rust/compiler/rustc_parse/src/parser/nonterminal.rs

## Purpose

`nonterminal.rs` implements parser support for macro-by-example nonterminal fragments such as `$x:expr`, `$x:item`, `$x:pat`, `$x:ty`, `$x:ident`, and `$x:vis`. It answers whether a token can start a given nonterminal and parses a concrete nonterminal into `ParseNtResult`.

The file is small but sits at an important boundary between macro matching and the regular Rust parser. It must be conservative enough for macro matching stability while still delegating to precise grammar parsers for actual fragment parsing.

## Important APIs and Data Structures

- `Parser::nonterminal_may_begin_with(kind, token)` returns whether a `NonterminalKind` may start with a token. Its `false` result is documented as a stability guarantee, so uncertain cases should return `true`.
- `Parser::parse_nonterminal(kind)` parses a requested `NonterminalKind` and returns a `ParseNtResult`.
- `get_macro_ident(token)` extracts an identifier acceptable for `:ident` captures, excluding `_`.
- `NonterminalKind` drives matching and parsing. Covered kinds include `TT`, `Item`, `Block`, `Stmt`, `Pat`, `Expr`, `Literal`, `Ty`, `Ident`, `Path`, `Meta`, `Vis`, `Lifetime`, and `Guard`.
- `MetaVarKind` is used in start-token checks for invisible metavariable expansions and for determining whether an interpolated fragment can behave like an identifier.
- `ParseNtResult` is defined in `mod.rs` and stores the parsed AST/token-tree payload for macro capture.

## Control Flow

`nonterminal_may_begin_with` first handles expression edition differences. `Expr2021` and earlier use `token.can_begin_expr()` but exclude `let` and `const` for compatibility. Current-edition `Expr` also permits `_` in macro parsing while still excluding `let`.

The start-token matcher then handles each nonterminal kind. Types defer to `can_begin_type`; identifiers use `get_macro_ident`; literals use `can_begin_literal_maybe_minus`; visibility accepts follow-set tokens, identifiers, lifetimes, invisible metavariables, or type-start tokens; blocks accept `{`, lifetimes, and compatible invisible metavariable origins; paths and meta items accept path starts and compatible invisible metavariables; patterns defer to `can_begin_pattern`; lifetimes accept lifetime tokens; guards accept `if` or a guard metavariable; token trees, items, and statements accept anything except close delimiters.

`parse_nonterminal` then dispatches by `NonterminalKind`. `TT` returns a raw token tree using `parse_token_tree`. `Item` calls `parse_item(ForceCollect::Yes, AllowConstBlockItems::Yes)` and errors if no item is found. `Block`, `Pat`, `Literal`, `Ty`, `Path`, and `Vis` use `collect_tokens_no_attrs` so their AST nodes retain token streams without accepting outer attributes where the macro fragment grammar forbids them. `Stmt`, `Expr`, `Meta`, and `Guard` delegate to their respective parser methods with forced token collection where needed.

Identifier and lifetime nonterminals are token-like: they inspect the current token, bump on success, and emit `UnexpectedNonterminal` diagnostics with pretty-printed token text on failure.

## Dependencies

This file imports token nonterminal and metavariable definitions from `rustc_ast::token`, pretty-printing from `rustc_ast_pretty::pprust`, diagnostics through `rustc_errors::PResult`, identifiers and keywords from `rustc_span`, and `UnexpectedNonterminal` from `crate::errors`.

It depends on sibling parser APIs for concrete grammar parsing: pattern recovery modes from `parser::pat`, and shared parser controls/types from `parser::{AllowConstBlockItems, FollowedByType, ForceCollect, ParseNtResult, Parser, PathStyle}`.

The implementation delegates to methods defined across parser modules: `parse_item`, `parse_stmt`, `parse_block`, `parse_pat_no_top_alt`, `parse_pat_no_top_guard`, `parse_expr_force_collect`, `parse_literal_maybe_minus`, `parse_ty_no_question_mark_recover`, `parse_path`, `parse_attr_item`, `parse_visibility`, `expect_match_arm_guard`, and `parse_token_tree`.

## Integration Points

Macro matching depends on `nonterminal_may_begin_with` to decide whether a matcher can start at the current token. Because a `false` result is a stability guarantee, this function constrains future grammar changes for macro compatibility.

Macro capture depends on `parse_nonterminal` producing the correct `ParseNtResult` variant with token preservation where later macro expansion or proc macro forwarding needs captured tokens. The comment in `parse_nonterminal` explicitly notes that token capture is always forced for nonterminals that may need it because macro_rules captures can be passed onward to proc macros.

Edition behavior is integrated into expression and pattern kinds. `Expr2021`, current `Expr`, `PatParam`, and `PatWithOr` all route to different parser behavior or start-token rules to preserve edition and macro-fragment semantics.

Visibility parsing is integrated with macro follow-set handling. `:vis` can be empty, so the start-token rule deliberately includes tokens that may follow a visibility fragment, plus private-keyword/metavariable cases.

## Risks

Returning `false` from `nonterminal_may_begin_with` is high risk because it promises the matcher will never begin with that token. Overly strict start-token logic can reject valid macro invocations or create macro compatibility hazards.

Expression fragment edition handling is subtle. The special cases for `let`, `const`, and `_` preserve backwards compatibility while supporting newer expression grammar. Changing these conditions can alter macro matching across editions.

`collect_tokens_no_attrs` usage is part of the fragment contract. Accidentally allowing attributes on fragments like `:block` or `:literal`, or failing to collect tokens for a fragment that can be forwarded to proc macros, would change macro semantics.

Invisible metavariable start checks must remain aligned with `MetaVarKind`. If the may-begin logic accepts an incompatible interpolated fragment, parsing can fail later in less clear ways; if it rejects a compatible one, macro matching can regress.

`get_macro_ident` intentionally excludes `_` from `:ident`. Relaxing that would be a language/macro behavior change rather than a simple parser cleanup.

## Test and Build Signals

Best tests are macro_rules UI tests covering each fragment specifier, including start-token edge cases, invisible/interpolated fragments, edition-specific expression fragments, visibility fragments that match empty input, and diagnostics for unexpected nonterminals.

Build and regression signals should include `rustc_parse` parser tests plus compiletest suites for macros and proc-macro forwarding. Changes to `:expr`, `:pat`, `:vis`, or `:ident` should be checked against edition-specific macro tests because this file encodes compatibility behavior directly.

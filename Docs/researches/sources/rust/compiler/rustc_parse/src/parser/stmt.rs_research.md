# Research: sources/rust/compiler/rustc_parse/src/parser/stmt.rs

## Purpose

`stmt.rs` implements statement and block parsing for `rustc_parse`. It handles `let` and `super let` locals, items in blocks, empty statements, expression statements, statement macros, semicolon capture, block bodies, and diagnostics/recovery for malformed locals, missing braces, missing semicolons, malformed loop labels, missing dots, and `let...else` mistakes.

## Important APIs and Data Structures

- Statement entry points are `parse_stmt`, `parse_stmt_without_recovery`, and `parse_full_stmt`.
- Local/block entry points include `parse_local`, `parse_initializer`, `parse_block`, `parse_inner_attrs_and_block`, `parse_block_common`, and `parse_block_tail`.
- Statement-specific helpers include `parse_stmt_path_start`, `parse_stmt_mac`, `recover_stmt_local_after_let`, `error_outer_attrs`, `error_block_no_opening_brace_msg`, `suggest_fixes_misparsed_for_loop_head`, `recover_missing_let_else`, `recover_missing_dot`, and `try_recover_let_missing_semi`.
- Constructors `mk_stmt`, `mk_stmt_err`, `mk_block`, and `mk_block_err` create AST nodes.
- Primary AST structures are `Stmt`, `StmtKind`, `Local`, `LocalKind`, `Block`, `Expr`, `ExprKind`, `MacCall`, `MacCallStmt`, and `MacStmtStyle`.

## Control Flow

`parse_stmt` wraps `parse_stmt_without_recovery` and falls back to statement recovery after emitting an error. `parse_stmt_without_recovery` parses outer attributes, handles statement metavariables, recovers `mut let`, branches on `super let` and `let`, recovers `mut`/`auto`/`var` declarations as missing-`let` locals, parses path-start statements before item parsing when needed, parses block items, handles `;`, or parses a restricted expression statement. It then augments stashed expression-in-pattern diagnostics via `pat.rs`.

`parse_stmt_path_start` first parses an expression-style path. If followed by `!`, it parses a statement macro through `parse_stmt_mac`; otherwise it may become a struct literal or path expression and then continues through dot/call and associative expression parsing. `parse_stmt_mac` distinguishes brace-delimited statement macros from expression macros based on delimiters and following tokens.

`parse_local` parses the pattern and optional colon through `parse_pat_before_ty`, attempts type parsing with a snapshot for `:` versus `=` recovery, parses optional initializer, and builds `LocalKind::Decl`, `Init`, or `InitElse`. `let...else` blocks are validated for unsupported `else if`, lazy boolean operators, and trailing-brace expressions that need parentheses.

Block parsing enters through `parse_block` or `parse_inner_attrs_and_block`, consumes `{`, parses inner attributes, handles struct-literal suggestions, then `parse_block_tail` loops `parse_full_stmt` until `}` or EOF. `parse_full_stmt` consumes or requires semicolons depending on statement kind, expression classification, macro style, and recovery mode.

## Dependencies

This file depends on `rustc_ast` statement/block/local/expression/macro structures, token and delimiter types, classification helpers for trailing braces and semicolon requirements, AST visitors, `rustc_errors`, `rustc_span`, `thin_vec`, parser attribute APIs, diagnostics recovery modes, pattern parsing (`PatternLocation`, `RecoverComma`), path parsing (`PathStyle`), parser core controls such as `ForceCollect`, `Restrictions`, `BlockMode`, `SemiColonMode`, and diagnostics in `crate::errors`.

## Integration Points

The block parser is used by expression, item, function-body, and control-flow parsers. Local parsing integrates directly with `pat.rs` for binding patterns and with type/expression parsers for annotations and initializers. Statement macro parsing integrates with token collection and later expansion by preserving `MacCallStmt` style. `parse_full_stmt` is the boundary that enforces semicolon rules before AST lowering/type checking. Error recovery uses expression parser helpers such as turbofish checking, ternary recovery, colon-as-semi recovery, and missing-dot suggestions.

## Risks

Statement parsing sits at the boundary between item, expression, macro, and local grammars; changing branch order can cause valid items to be parsed as expressions or path-start statements. Semicolon handling is delicate because `parse_stmt_without_recovery` can leave semicolons unconsumed while `parse_full_stmt` consumes and may convert `Expr` to `Semi`. Local parsing uses parser snapshots to decide whether `:` was a type annotation or assignment typo, and incorrect restoration can cascade through the rest of the block. Recovery diagnostics parse speculative statements and blocks, so changes can accidentally emit delayed bugs or consume tokens during diagnostics.

## Test and Build Signals

Relevant signals include parser unit tests for expression parsing, attributes in function bodies, token-stream conversion, lookahead inside blocks, and out-of-line module parsing in `tests.rs`. UI parser tests should cover `let`, `let...else`, missing semicolons, malformed labels, statement macros, missing braces, colon-as-semi, and missing-dot recovery. Build signals include correct AST statement kinds, stable macro token collection, no extra diagnostics in recovered blocks, and no regressions in rustfix applicability for local-declaration suggestions.

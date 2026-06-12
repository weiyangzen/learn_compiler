# Research: sources/rust/compiler/rustc_parse/src/parser/expr.rs

## Purpose

`expr.rs` implements Rust expression parsing for `rustc_parse::parser::Parser`. It covers the public entry points for expression parsing, precedence/associativity handling, prefix and postfix operators, literals, closures, control-flow expressions, match arms and guards, async/gen/try blocks, builtin expression forms, struct expressions, and expression AST construction helpers. The file also carries a large amount of parser-level recovery so malformed Rust can still produce useful diagnostics and partial AST nodes.

## Important APIs/Data Structures

- `Parser::parse_expr()`, `parse_expr_force_collect()`, and `parse_expr_res()` are the primary expression entry points. They parse outer attributes, apply `Restrictions`, and return `Box<Expr>` values or `(Box<Expr>, bool)` when callers need to know whether an associative expression was parsed.
- `Parser::parse_expr_assoc_with()` and `parse_expr_assoc_rest_with()` implement precedence climbing over `AssocOp`, using `ExprPrecedence`, `Fixity`, and `Bound<ExprPrecedence>`.
- `Parser::parse_expr_prefix()`, `parse_expr_dot_or_call()`, `parse_expr_dot_or_call_with()`, `parse_dot_suffix_expr()`, and `parse_expr_bottom()` divide expression parsing into prefix, postfix, and atom/bottom layers.
- Control-flow parsers include `parse_expr_if()`, `parse_expr_cond()`, `parse_expr_let()`, `parse_expr_for()`, `parse_expr_while()`, `parse_expr_loop()`, `parse_expr_match()`, `parse_expr_break()`, `parse_expr_continue()`, `parse_expr_return()`, `parse_expr_yield()`, `parse_expr_yeet()`, and `parse_expr_become()`.
- Closure and coroutine-related APIs include `parse_expr_closure()`, `parse_capture_clause()`, `parse_fn_block_decl()`, `parse_fn_block_param()`, `parse_closure_block_body()`, and `parse_gen_block()`.
- Match parsing is centered on `parse_match_block()`, `parse_arm()`, `parse_match_arm_pat_and_guard()`, `parse_match_arm_guard()`, `expect_match_arm_guard()`, and `parse_match_guard_condition()`.
- Struct expression parsing uses `maybe_parse_struct_expr()`, `parse_expr_struct()`, `parse_struct_fields()`, and `parse_expr_field()`.
- Literal helpers include `parse_str_lit()`, `eat_token_lit()`, `parse_token_lit()`, `parse_meta_item_lit()`, `parse_literal_maybe_minus()`, `recover_after_dot()`, and `break_up_float()`.
- `DestructuredFloat` models how a float token after `.` can be split into tuple-field access components.
- `LetChainsPolicy` and `CondChecker` validate where `let` pseudo-expressions are allowed inside conditions and guards.
- AST constructors such as `mk_expr_with_attrs()`, `mk_expr()`, `mk_expr_err()`, `mk_unit_expr()`, `mk_closure_expr()`, `mk_range()`, `mk_binary()`, `mk_unary()`, `mk_call()`, `mk_index()`, `mk_await_expr()`, and `mk_use_expr()` centralize expression node creation.

## Control Flow

The top-level flow starts in `parse_expr()`: clear any current closure recovery state, parse outer attributes, and delegate to `parse_expr_res(Restrictions::empty(), attrs)`. `parse_expr_res()` temporarily applies restrictions and calls `parse_expr_assoc_with()`.

Associative parsing first parses a prefix expression or a prefix range (`..`, `..=`, deprecated `...`). `parse_expr_assoc_rest_with()` then loops while the current token maps to an `AssocOp` and its precedence is high enough. It handles comparison-chain recovery, invalid operators such as `===`, `!==`, `<>`, `<=>`, postfix increment/decrement recovery, casts, ranges, assignments, assignment operators, and binary operators. For normal binary or assignment-like operators it recursively parses the right-hand side with an adjusted precedence bound based on operator fixity, then builds the corresponding `ExprKind`.

Prefix parsing recognizes `!`, `~` recovery, unary `-`, dereference `*`, borrow/reference forms `&`, `&&`, removed `box expr`, gated `move(expr)`, leading `+` diagnostics, prefix increment recovery, and mistaken `not expr` recovery. Everything else falls through to `parse_expr_dot_or_call()`.

Postfix parsing starts with `parse_expr_bottom()` and repeatedly consumes `?`, `.suffix`, calls, and indexing. Dot suffix parsing supports `.await`, `.use`, postfix `.match`, postfix `.yield`, method calls, field access, tuple field access, and float token splitting for forms like `foo.1.2`. Cast parsing performs a second postfix pass specifically to diagnose illegal postfix operations after casts.

`parse_expr_bottom()` is the dispatch table for atomic and keyword-led expressions. It handles metavariable expression/literal/block/path segments, literals, tuple/paren expressions, blocks, closures, arrays/repeats, builtins, paths and macros, control-flow keywords, labels, unsafe/const/try/gen/async blocks, return/break/continue/yield/yeet/become, `let` pseudo-expressions, underscore expressions, and edition-sensitive `async`/`await` behavior.

Control-flow parsers build the expected `ExprKind` variants while also enforcing context restrictions. `if` and `while` parse conditions with `NO_STRUCT_LITERAL | ALLOW_LET`, then run `CondChecker`. `for` parses a pattern, requires or recovers `in`, then parses the iterator expression without struct literals. Loops parse inner attributes and blocks. `match` parses a scrutinee without struct literals, then parses arms until `}`. Arms parse outer attributes, pattern plus optional guard, `=>`, body expression under statement-expression restrictions, and comma recovery.

Struct expressions are parsed when a path is followed by `{` and restrictions permit struct literals. `parse_struct_fields()` loops over fields until the closing delimiter, supports `..base`/`..` rest syntax, shorthand fields, full `name: expr` fields, attribute collection, comma recovery, and special recovery for async blocks in Rust 2015.

## Dependencies

This file depends heavily on `rustc_ast` expression, pattern, token, path, closure, block, match, literal, and visitor types. It uses `rustc_ast::util::parser` for `AssocOp`, precedence, fixity, and let-scrutinee precedence. It depends on `rustc_errors` for `PResult`, diagnostics, stashing, and applicability, and on `rustc_span` for spans, symbols, editions, identifiers, and byte positions. It uses parser-local modules for pattern parsing (`super::pat`), type parsing (`super::ty`), diagnostics snapshots, and core parser support types such as `AttrWrapper`, `Restrictions`, `ForceCollect`, `SeqSep`, and `TokenType`. Diagnostics and recovery payloads come from `crate::errors`.

## Integration Points

Other parser modules call these APIs whenever grammar production requires an expression, optional expression, literal, condition, match guard, const argument expression, or block-like expression. Token collection integrates parsed expressions with macro expansion and attribute preservation via `collect_tokens_for_expr()` and `parse_expr_force_collect()`. Pattern parsing is used by `let`, `for`, and match arm parsers. Type parsing is used by casts, builtin forms, closure return types, `type_ascribe`, unsafe binder casts, and struct/path disambiguation. Feature gating is recorded through `psess.gated_spans` for syntax such as move expressions, postfix match, yield expressions, async for loops, try blocks, gen blocks, ergonomic clones, builtin syntax, and closure lifetime binders.

The file also records parser ambiguity data through `psess.ambiguous_block_expr_parse`, emits lints such as `BREAK_WITH_LABEL_AND_LOOP`, and stashes diagnostics such as generic arguments in field expressions. `CondChecker` mutates parsed condition ASTs to mark recovered invalid `let` chains, so downstream stages receive explicit `Recovered` markers instead of re-inferring parser context.

## Risks

Expression parsing is highly context-sensitive. Incorrect `Restrictions` propagation can misparse struct literals in conditions, let expressions in forbidden positions, pattern-like syntax during recovery, or const-expression generic delimiters. The precedence climber has several special cases for ranges, casts, comparisons, and statement-complete expressions; changes around `AssocOp`, `Fixity`, or token classification can cause broad parse regressions.

Recovery paths frequently restore snapshots, emit diagnostics, and then continue with synthetic `ExprKind::Err` or rewritten AST. These paths are valuable but fragile: a recovery that consumes one token too many can hide the real parse error or corrupt subsequent parsing. Float splitting after `.` depends on source snippets matching token text, and macro/metavariable invisible delimiters need careful handling to avoid duplicate diagnostics. Feature-gated syntax is parsed before later validation, so missing gates or wrong span choices can affect diagnostics and edition behavior.

`CondChecker` is another risk area because it walks already parsed expression trees and rewrites `Recovered` state based on operator context, edition, and nested depth. Changes to `ExprKind` variants or condition grammar should be reflected there.

## Test/Build Signals

Useful build signals are successful compilation of `rustc_parse` and parser-dependent crates, plus UI tests that exercise expression grammar and diagnostics. High-value parser test coverage includes operator precedence and associativity, ranges, casts followed by postfix syntax, chained comparisons, invalid JavaScript/PHP/C++-style operators, tuple field access with float-looking tokens, closures with and without explicit return blocks, async/gen/try blocks, let chains across editions, match guards, missing match-arm commas, malformed struct literals, array-versus-block recovery, labels and unclosed char literals, builtin expressions, and macro/metavariable expression parsing. Diagnostic tests should check both emitted errors and recovered AST behavior where the parser intentionally continues.

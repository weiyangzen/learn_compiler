# Research: sources/rust/compiler/rustc_ast_lowering/src/expr.rs

## Purpose

This file lowers AST expressions into HIR expressions and implements many expression-level desugarings. It handles direct AST-to-HIR expression mapping, feature-gated constructs, generated HIR helper construction, and lowering-time diagnostics for expression forms whose meaning is established before type checking.

Major responsibilities include lowering ordinary expressions, blocks, literals, assignments, ranges, loops, `for`/`for await`, `await`, `?`, `try` blocks, `do yeet`, `yield`, `move(...)`, legacy const-generic call syntax, and compiler-generated helper expressions.

## Important APIs/data structures

- `LoweringContext::lower_expr` and `lower_expr_mut` are the main expression lowering entry points.
- `WillCreateDefIdsVisitor` detects AST subexpressions that would create definitions, used to reject invalid legacy const-generic arguments.
- `MoveExprInitializer`, `MoveExprInitializerFinder`, `MoveExprState`, and `MoveExprOccurrence` support the `move(...)` closure capture feature.
- `with_move_expr_bindings` maintains a stack of optional move-expression state while lowering nested expressions.
- `record_move_expr` assigns synthetic names like `__move_expr_0` and records HIR bindings.
- Desugaring helpers include `lower_expr_while_in_loop_scope`, `lower_expr_try_block`, `make_desugared_coroutine_expr`, `lower_expr_await`, `make_lowered_await`, `lower_expr_assign`, `destructure_assign`, `lower_expr_for`, `lower_expr_try`, and `lower_expr_yeet`.
- Scope helpers include `lower_label`, `lower_loop_destination`, `lower_jump_destination`, `with_try_block_scope`, `with_loop_scope`, and `with_loop_condition_scope`.
- HIR construction helpers include `expr`, `expr_call`, `expr_match`, `expr_drop_temps`, `expr_lang_item_path`, `expr_ident`, `expr_unsafe`, `expr_block`, `expr_ref`, `expr_field`, and `arm`.
- `FutureKind` customizes await lowering for regular futures versus async iterators in `for await`.

## Control flow

`lower_expr_mut` wraps the main dispatch in `ensure_sufficient_stack`. It special-cases parentheses, `for` loops, and closures because those forms need id/span/attribute handling that does not fit the common path. Other expressions get a lowered HIR id via `lower_node_id`, have attributes lowered, and then match on `ExprKind`.

Simple expression forms lower directly: arrays, tuples, calls, method calls, unary/binary operations, literals, casts, borrows, `let` expressions, fields, indices, paths, returns, breaks, continues, inline asm, format args, offset-of, structs, unsafe binder casts, and error nodes.

Several AST forms desugar into HIR:

- `while` lowers to a loop containing an if/break structure, with condition temporaries scoped to preserve drop semantics.
- `try` blocks lower their tail expression through `Try::from_output` and record a try-block scope for `?` desugaring.
- `.await` lowers into a match over `IntoFuture::into_future`, an internal loop that polls a pinned awaitee, and a yield assigning `_task_context`.
- `for` lowers through `IntoIterator::into_iter`, a match binding `iter`, a loop, and an inner `Iterator::next` match. `for await` instead uses async iterator lang items and await lowering for `poll_next`.
- Destructuring assignment converts complex left-hand expressions into a pattern plus follow-up assignment statements.
- Range expressions lower to lang-item struct construction or `RangeInclusive::new` depending on feature gates and range form.
- `?` lowers to `Try::branch` plus `ControlFlow::{Break,Continue}` arms, returning or breaking to a try block as needed.
- `do yeet` lowers through `TryTraitFromYeet` and either returns or breaks to an enclosing try block.
- `yield` handles coroutine, gen, async gen, and invalid contexts distinctly.

At the bottom of the file, helper methods build small HIR fragments with fresh ids. These are heavily reused by desugarings and by sibling modules such as closure and format lowering.

## Dependencies

The file depends on `rustc_ast` expression, pattern, token, and visitor types; `rustc_hir` expression, pattern, lang-item, and target types; `rustc_middle::ty::TyCtxt`; diagnostics from `errors.rs`; `rustc_session` literal/feature diagnostics; span/symbol utilities from `rustc_span`; and arena allocation/state methods on `LoweringContext`.

It also integrates with `expr/closure.rs` via `mod closure`, because closure-specific lowering is implemented as additional `LoweringContext` methods.

## Integration points

Expression lowering is one of the central consumers of AST lowering context. It calls into type/path/pattern/block/function lowering helpers, resolver hooks for legacy const generics and labels, `TyCtxt` feature flags and lang items, the diagnostic context, and HIR arena allocation.

Generated HIR from this file feeds HIR indexing, type checking, MIR lowering, async/coroutine transformation, and diagnostics. Span marking with `DesugaringKind` is an important integration point for diagnostics, feature gates, and stability of compiler-generated code.

## Risks

- Desugarings must preserve evaluation order and temporary drop semantics; `while`, `for`, `format_args`, legacy const generics, and destructuring assignment are particularly sensitive.
- HIR ids and owner-local ids must be generated through the correct helper. Reusing or skipping ids can break HIR indexing.
- Await and async-gen lowering depends on `_task_context`, lang items, unsafe pin construction, and correct coroutine context tracking.
- Loop and try scopes must be restored after nested lowering or `break`, `continue`, `?`, and `yeet` target the wrong owner/scope.
- `move(...)` support depends on closure lowering installing `MoveExprState`; outside that context it must emit a targeted error.
- Feature gates alter behavior for move expressions, yield expressions, new ranges, async gen, for-await, try trait support, and track-caller forwarding.
- Several invalid constructs still lower to HIR with error nodes or fake expressions so later compiler phases can continue.

## Test/build signals

Relevant tests should cover expression UI diagnostics, AST-to-HIR lowering output, async/await, async gen, gen blocks, for/for-await loops, `?` and try blocks, `do yeet`, legacy const generics, destructuring assignment, range lowering with and without `new_range`, never-pattern match arms, yield misuse, and `move(...)` closure capture behavior.

Compiler build signals include successful `rustc_ast_lowering` compilation, no HIR indexing delayed bugs, and downstream type-check/MIR tests that exercise generated lang-item calls and scopes.

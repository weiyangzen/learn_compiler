# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_method_eager_lazy.rs

## Purpose
This handler provides paired assists for eager/lazy method variants, such as `unwrap_or` to `unwrap_or_else`, `ok_or` to `ok_or_else`, `and` to `and_then`, `then_some` to `then`, and the reverse direction. It rewrites the method name and converts the argument between a value/call and a closure/call expression.

## Important APIs/Data Structures
The entry points are `replace_with_lazy_method(acc, ctx)` and `replace_with_eager_method(acc, ctx)`. Helpers include `lazy_method_name`, `eager_method_name`, `ends_is`, `into_closure`, and `into_call`. The implementation works with `ast::MethodCallExpr`, `ast::Expr`, `HasArgList`, `hir::Semantics`, `ide_db::defs::Definition`, and `resolve_method_call_as_callable`.

## Control Flow
The lazy rewrite finds the selected method call, resolves it as a callable, obtains the receiver type and parameter count, derives a candidate lazy method name, and searches receiver method candidates visible in the current scope. It requires the candidate lazy method to have a closure-like first explicit parameter. The edit replaces the method name and wraps the original argument in a closure unless it is already a zero-argument function call that can be passed directly.

The eager rewrite performs the inverse. It requires the current method argument type to implement `FnOnce`, derives an eager method name, checks that a matching eager method exists, and replaces the closure argument with its body when safe. Single-parameter closures are only unwrapped when the parameter is unused; otherwise the closure is called with no arguments instead.

## Dependencies
The handler depends heavily on HIR method resolution and trait candidate iteration to avoid offering rewrites for unrelated method names. It uses `Definition::Local(...).usages(sema).at_least_one()` to decide whether a closure parameter is used. Syntax construction uses `syntax::ast::make`, `SyntaxFactory`, and local `wrap_paren_in_call`.

## Integration Points
The assists are registered as `replace_with_lazy_method` and `replace_with_eager_method`. They are generic over visible methods rather than hard-coded only to standard library types, so they integrate with user-defined eager/lazy method pairs if the naming and callable signatures match.

## Risks
The file contains FIXME notes that parameter shape checks are incomplete; it tests for `FnOnce` but does not fully validate `() -> T` equivalence. Replacing a closure with its body is semantics-sensitive if captures, moves, side effects, or parameter use are misclassified. Name derivation is convention-based, so candidate validation through method lookup is essential.

## Test/Build Signals
Tests cover simple values, calls, blocks, `or`/`or_else`, `and`/`and_then`, `then`/`then_some`, parameter-used closures, and parenthesization of callable expressions. Passing these tests indicates both semantic gating and AST rewriting are functioning.

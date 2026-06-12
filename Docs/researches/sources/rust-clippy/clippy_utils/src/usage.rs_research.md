# Research: sources/rust-clippy/clippy_utils/src/usage.rs

## Purpose
This module analyzes expression usage: local mutation, parameter usage, todo/unimplemented stubs, control-flow macro risk, local-use-after-expression checks, and place locality.

## Important APIs/data structures
Public functions include `mutated_variables`, `is_potentially_mutated`, `is_potentially_local_place`, `BindingUsageFinder::are_params_used`, `is_todo_unimplemented_macro`, `is_todo_unimplemented_stub`, `contains_todo_unimplement_macro`, `contains_return_break_continue_macro`, `local_used_in`, and `local_used_after_expr`. `MutVarsDelegate` implements `ExprUseVisitor::Delegate`. `ParamBindingIdCollector` and `BindingUsageFinder` are HIR visitors.

## Control flow
Mutation analysis walks an expression with `ExprUseVisitor`, recording local mutable borrows and mutations. Upvars cause the result to become unknown, so callers conservatively treat the variable as potentially mutated. Parameter-use detection collects binding IDs from body parameters and stops when a path resolves to one. Todo/stub helpers inspect root macro calls or block tail expressions. Local-use-after-expression scans the enclosing block after a target expression, with special handling for enclosing loops or multi-call closures.

## Dependencies
The module depends on `crate::macros::root_macro_call_first_node`, `crate::res::MaybeResPath`, `crate::visitors` traversal helpers, `crate::sym`, and utility functions such as `get_enclosing_block` and `get_enclosing_loop_or_multi_call_closure`. It uses rustc HIR visitors, `ExprUseVisitor`, place data, `LateContext`, and borrow kinds.

## Integration points
Lints use this file when they need conservative answers about whether a variable can be moved, removed, rewritten, or whether a function body is only a placeholder. The local-use helpers integrate with broader Clippy visitor utilities rather than manually traversing full HIR trees.

## Risks
Mutation detection is conservative around upvars because exact captured IDs are unavailable in the visitor path used here. Macro-expanded control flow is treated as risky. `local_used_after_expr` depends on correctly finding the enclosing block and can be conservative around loops and closures that may execute multiple times.

## Test/build signals
There are no local tests. Behavior is validated through lints that rely on mutation/use detection and through compile-time compatibility with rustc HIR and expression-use visitor APIs.

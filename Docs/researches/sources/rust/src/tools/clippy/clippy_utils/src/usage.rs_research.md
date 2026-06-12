# Research: sources/rust/src/tools/clippy/clippy_utils/src/usage.rs

## Purpose
This file provides HIR usage-analysis helpers for Clippy lints. It detects potentially mutated locals, checks parameter usage, identifies `todo!`/`unimplemented!` stubs, detects control-flow-like macro expressions, and determines whether locals are used in or after a given expression.

## Important APIs/Data Structures
- `mutated_variables(expr, cx)` returns mutated local `HirId`s or `None` when mutation cannot be determined.
- `is_potentially_mutated` and `is_potentially_local_place` are conservative wrappers over mutation information.
- `MutVarsDelegate` implements `ExprUseVisitor::Delegate` to record mutable borrows and mutations.
- `ParamBindingIdCollector` collects binding ids from function/closure parameters.
- `BindingUsageFinder::are_params_used` detects whether any collected parameter binding is referenced.
- Macro/control-flow helpers include `is_todo_unimplemented_macro`, `is_todo_unimplemented_stub`, `contains_todo_unimplement_macro`, and `contains_return_break_continue_macro`.
- Local-use helpers include `local_used_in` and `local_used_after_expr`.

## Control Flow
Mutation detection runs rustc's `ExprUseVisitor` over an expression. Mutable borrows and mutations of local places insert the local id. Upvars set a `skip` flag because the visitor cannot identify the exact captured node id here; callers then treat the result as unknown and therefore potentially mutated.

Parameter usage collection first walks all parameter patterns to collect binding ids, then visits paths in the body and breaks on the first `Res::Local` match. Macro stub helpers use root macro-call diagnostic names to identify `todo!` and `unimplemented!`, including the final expression or statement of a block. Local-use helpers walk expressions with Clippy visitor helpers, optionally skipping closures or handling loops/multi-call closures conservatively when checking use after an expression.

## Dependencies
The file depends on Clippy macro utilities, `MaybeResPath`, visitor helpers, `get_enclosing_loop_or_multi_call_closure`, `get_enclosing_block`, `sym`, rustc HIR visitors and expression nodes, `ExprUseVisitor`, HIR places, `LateContext`, and rustc type borrow kinds.

## Integration Points
Lints use these helpers when deciding whether transformations are safe around mutation, unused parameters, placeholder implementations, early-return macros, or moved/borrowed locals. The macro helpers integrate with diagnostic names defined in `sym.rs`.

## Risks
The module is intentionally conservative: upvars make mutation unknown, macro expansion can make control flow opaque, and loop or multi-call closure contexts force broader "used after" checks. `contains_return_break_continue_macro` treats any expression from expansion as a break condition, which avoids unsafe suggestions but can suppress lints. Parameter usage only checks local path references and does not encode semantic use beyond HIR path resolution.

## Test/Build Signals
There are no local unit tests. Coverage should come from Clippy UI tests for mutation-sensitive suggestions, unused-parameter logic, `todo!`/`unimplemented!` stub handling, macro-expanded returns/breaks/continues, and local lifetime/use-after analyses.

# Research: sources/rust-clippy/clippy_lints/src/loops/infinite_loop.rs

## Purpose
This file implements `INFINITE_LOOP`, warning when a loop appears infinite inside a function whose return type is not `!`. It documents intentional non-returning behavior and helps catch accidental missing exits.

## Important APIs/data structures
The entry point is `check(cx, expr, loop_block, label)`. `LoopVisitor` walks the loop body and records whether any reachable `break`, `return`, labeled `continue` to an outer loop, or call to a never-returning function makes the loop finite. Helpers include `get_parent_fn_ret_ty`, `is_never_return`, `is_inside_unawaited_async_block`, and `is_async_block_awaited`.

## Control flow
The checker skips lint-allowed nodes, loops outside functions, functions already returning `!`, unawaited async blocks, external macros, and proc macros. It then walks the loop block. `LoopVisitor` treats breaks to the current loop, returns, outer continues, and calls to functions returning never as finite exits. If no finite path is found, a diagnostic is emitted, optionally suggesting `-> !` when the enclosing function has default return and its body is a never expression.

## Dependencies
The module depends on HIR parent traversal, coroutine and async HIR shapes, return type syntax, function signature queries, `fn_def_id`, `is_never_expr`, and lint allowance checks.

## Integration points
`loops/mod.rs` calls this on explicit `loop` expressions after `empty_loop` and `while_let_loop`. The lint shares the same loop expression span but has separate suppression for macro and async-block cases.

## Risks
The analysis is conservative and syntactic; complex control flow or never-returning abstractions may be missed. Async block handling intentionally avoids spawned or assigned futures that are not awaited. Labeled loop tracking must distinguish inner from outer loops.

## Test/build signals
Tests should cover plain infinite loops, breaks and returns, nested labeled loops, outer continues, calls to never-returning functions, functions returning `!`, async functions and async blocks, allowed lints, macros, and `-> !` suggestions.

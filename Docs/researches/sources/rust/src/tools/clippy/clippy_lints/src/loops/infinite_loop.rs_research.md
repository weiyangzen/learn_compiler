# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/infinite_loop.rs

## Purpose
This file implements the `INFINITE_LOOP` subcheck for Clippy's loop lint pass. It detects `loop { ... }` bodies that appear to run forever inside functions, methods, or closures whose return type is not `!`, and emits guidance to add a terminating `break`/`return` or document intentional divergence with `-> !`.

## Important APIs/Data Structures
The main API is `check(cx, expr, loop_block, label)`, called by `loops/mod.rs` for plain `loop` expressions. `LoopVisitor` walks the loop body and records whether the target loop can terminate. Helper routines include `get_parent_fn_ret_ty`, `is_never_return`, `is_inside_unawaited_async_block`, and `is_async_block_awaited`.

## Control Flow
The check first skips allowed lints, loops outside callable bodies, parent functions already returning never, unawaited async blocks, external macros, and proc macros. It then visits the loop body. `break`, `continue` to an outer label, `return`, and calls to functions returning `!` make the loop finite for lint purposes. If no finite exit is found, the lint reports the loop and may suggest adding `-> !` when the enclosing body itself has never type but no explicit return type.

## Dependencies
It depends on Rust HIR node traversal, function signature/type APIs, span diagnostics, `clippy_utils` helpers such as `fn_def_id`, `is_lint_allowed`, `is_never_expr`, and macro/proc-macro detection.

## Integration Points
`loops/mod.rs` invokes this only for `ExprKind::Loop(_, _, LoopSource::Loop, _)`, after `empty_loop` and `while_let_loop` checks. It shares the `INFINITE_LOOP` lint declared in the loop module.

## Risks
The analysis is syntactic and conservative around async blocks and labels. Incorrect label-depth handling could produce false positives for nested loops. The never-return suggestion depends on HIR/body type interpretation and may be only `MaybeIncorrect`.

## Test/Build Signals
Expected coverage should include labeled breaks/continues, nested loops, functions returning `!`, async functions/blocks, proc macros, and never-returning calls. Build signals are Rust compiler HIR API compatibility and Clippy UI tests for `INFINITE_LOOP`.

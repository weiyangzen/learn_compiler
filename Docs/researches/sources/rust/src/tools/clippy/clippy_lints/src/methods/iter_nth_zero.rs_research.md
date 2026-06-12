# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_nth_zero.rs

## Purpose
Detects `.nth(0)` on `Iterator` and suggests `.next()`, except inside an implementation of `Iterator::next` where the call could be intentional or recursive-context-sensitive.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, arg)`. It uses `ConstEvalCtxt` and `Constant::Int(0)` to evaluate the nth argument.

## Control Flow
The lint first finds the enclosing item and its `DefId`, confirms the called method belongs to `Iterator`, evaluates the argument as the constant integer zero, and checks the enclosing item is not the `IteratorNext` lang item. On success it emits `ITER_NTH_ZERO` and rewrites `receiver.nth(0)` to `receiver.next()`.

## Dependencies
Uses Clippy constant evaluation, diagnostic item checks, source snippets, HIR owner lookup, and lang item recognition.

## Integration Points
Called by the method lint dispatcher for `nth` calls. It shares the lint declaration from the parent module.

## Risks
Constant evaluation is local and conservative; nontrivial zero expressions may not lint. The guard for `Iterator::next` prevents suggestions that might alter implementation semantics.

## Test/Build Signals
Tests should include literal zero, constant zero, nonzero arguments, macro/proc-macro contexts if applicable, and code inside an `Iterator::next` implementation.

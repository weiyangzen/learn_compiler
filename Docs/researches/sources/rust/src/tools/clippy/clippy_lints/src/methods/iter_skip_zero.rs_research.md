# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_skip_zero.rs

## Purpose
Warns about `.skip(0)` on iterators because it has no effect and can usually be removed.

## Important APIs/Data Structures
The entry point is `check(cx, expr, arg_expr)`. It evaluates the argument with `ConstEvalCtxt` and accepts only integer constant zero.

## Control Flow
The lint requires a non-expansion span, an `Iterator` method, a locally evaluated integer value of zero, and no proc-macro origin. It emits `ITER_SKIP_ZERO` at the argument span, suggests changing the value to `1` if skipping the first element was intended, and adds a note that the call is useless and should be removed.

## Dependencies
Uses Clippy constant evaluation, diagnostic emission, proc-macro detection, and type-based method resolution.

## Integration Points
Called from the method dispatcher for `skip` calls. It emits the parent module's `ITER_SKIP_ZERO`.

## Risks
The suggestion to use `1` is intentionally `MaybeIncorrect`; the more semantically accurate action is removal, but the diagnostic cannot safely rewrite the entire method call from only the argument span.

## Test/Build Signals
Tests should include literal and constant zero, nonzero values, macro expansions, proc-macro-generated code, and non-iterator methods named `skip`.

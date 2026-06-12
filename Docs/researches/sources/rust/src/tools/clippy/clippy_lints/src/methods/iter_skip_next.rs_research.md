# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_skip_next.rs

## Purpose
Detects `.skip(n).next()` on iterators and suggests `.nth(n)`, which expresses the same operation directly.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, arg)`. It inspects the receiver local binding to determine whether applying `.nth` would require the binding to be mutable.

## Control Flow
After confirming the method belongs to `Iterator`, it emits `ITER_SKIP_NEXT` over the `.skip(...).next()` suffix. If the skipped iterator receiver is a non-mutable local binding, the diagnostic adds a help note that the binding must become mutable and downgrades applicability. It then suggests replacing the suffix with `.nth(arg)`.

## Dependencies
Uses Clippy diagnostic helpers, local resolution helpers, source snippets, HIR pattern nodes, binding modes, and type-based method resolution.

## Integration Points
Called by method-chain linting when a `next` call follows `skip`. It emits through the parent lint declaration.

## Risks
The semantics of `.nth` consume from the iterator receiver, so mutability requirements are a key correctness issue. Non-local receiver forms may still require conservative applicability.

## Test/Build Signals
Tests should include mutable and immutable local iterators, temporary iterators, references, non-iterator `skip` methods, and exact span trimming.

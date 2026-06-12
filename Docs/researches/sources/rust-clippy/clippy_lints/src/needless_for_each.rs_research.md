# Research: sources/rust-clippy/clippy_lints/src/needless_for_each.rs

## Purpose
Implements `NEEDLESS_FOR_EACH`, a pedantic lint suggesting a `for` loop when `.iter().for_each(|x| { ... })` is less idiomatic than loop syntax.

## Important APIs/Data Structures
`NeedlessForEach` checks both statement expressions and block tail expressions. `RetCollector` records `return` spans in the closure body and whether any occur inside loops, allowing safe conversion of closure-level `return` to `continue` when possible.

## Control Flow
`check_expr` matches a `.for_each` method call whose receiver is a zero-arg iterator method call on a simple receiver and whose callee belongs to `Iterator`. It requires the iterator receiver type to have an iter method, the closure body to be non-unsafe, and a closure argument. It adjusts applicability if closure parameters have explicit types, skips `return` inside nested loops, converts closure-level returns to continues when needed, builds a `for param in receiver body` suggestion, and emits it over the outer statement/expression span.

## Dependencies
The lint depends on HIR method-call and closure metadata, type resolution for `Iterator`, `has_iter_method`, snippets, block safety mode, and HIR visiting.

## Integration Points
Registered by `declare_lint_pass!(NeedlessForEach => [NEEDLESS_FOR_EACH])`. It is intentionally scoped to simple `.iter().for_each(...)` shapes rather than arbitrary iterator chains where `for_each` may be clearer.

## Risks
The lint skips long call chains and unsafe closure bodies to avoid awkward or incorrect suggestions. Return conversion can be `MaybeIncorrect` because closure return and loop continue are not always identical in complex control flow.

## Test/Build Signals
Tests should cover simple iter/iter_mut/into_iter cases, long chains skipped, function arguments to `for_each`, closure block and expression bodies, unsafe blocks, explicit parameter types, returns inside and outside nested loops, macro snippets, and tail-expression placement.

# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_for_each.rs

## Purpose
Implements `NEEDLESS_FOR_EACH`, suggesting a `for` loop when `.iter().for_each(|x| { ... })` is less idiomatic.

## Important APIs/Data Structures
`check_expr` recognizes the call shape and builds the replacement. `RetCollector` records `return` spans in closure bodies and detects returns inside loops, where conversion would need labels. `is_let_desugar` handles closure block formatting.

## Control Flow
Statement and block callbacks pass expression statements or tail expressions to `check_expr`. The checker requires a `for_each` method from `Iterator`, an immediate zero-arg iterator method receiver of a simple shape, a standard iterable receiver, and a closure body that is not an unsafe block. It builds a `for pat in recv body` suggestion and may also suggest replacing closure `return` with `continue`.

## Dependencies
Uses HIR method calls, closures, type-based definitions, `has_iter_method`, snippets, type inference indicators, visitor traversal, and diagnostics.

## Integration Points
Registered as a late pass over statements and blocks.

## Risks
The lint skips long call chains and unsafe closure blocks to avoid awkward or incorrect rewrites. Explicit closure parameter types downgrade applicability because type inference may change.

## Test/Build Signals
Tests should cover simple iter/for_each, call chains skipped, function pointers, closure expressions and blocks, unsafe blocks, explicit parameter types, returns, returns inside loops, macro snippets, arrays/calls/paths as receivers, and custom iter methods.

# Research: sources/rust/src/tools/clippy/clippy_lints/src/infinite_iter.rs

## Purpose
This file implements `INFINITE_ITER` and `MAYBE_INFINITE_ITER`, detecting iterator expressions that are definitely or possibly infinite when consumed by completing operations.

## Important APIs/Data Structures
`Finiteness` models `Infinite`, `MaybeInfinite`, and `Finite`, with `and`/`or` combinators. `Heuristic` specifies how iterator adapter methods propagate finiteness. `HEURISTICS`, `POSSIBLY_COMPLETING_METHODS`, and `COMPLETING_METHODS` list known iterator-producing and iterator-consuming methods.

## Control Flow
`check_expr` calls `complete_infinite_iter` and emits the appropriate lint if the expression consumes an infinite or maybe-infinite iterator. `is_infinite` classifies sources and adapters, including `iter::repeat`, open-ended ranges, `cycle`, propagation through adapters, `zip`/`chain`, and some closure bodies. `complete_infinite_iter` identifies methods that exhaust iterators, methods that may exhaust them, `last` on non-double-ended iterators, collection into standard containers, and comparisons between infinite expressions.

## Dependencies
The module depends on diagnostic item lookup for `iter_repeat` and `DoubleEndedIterator`, trait implementation checks, HIR range recognition, method-call names, expression typing, and Clippy diagnostics.

## Integration Points
This standalone late lint is correctness-oriented for guaranteed infinite consumption and pedantic for possible infinite consumption. It relies on method-name heuristics rather than a full iterator dataflow model.

## Risks
The heuristic tables can miss new iterator methods or over/under-approximate custom methods with the same names and argument counts. It intentionally does not analyze user-provided termination inside closures beyond classifying some methods as maybe infinite.

## Test/Build Signals
Tests should cover repeat, open-ended ranges, cycle, chain, zip, take_while, scan, collect into supported containers, `last` on double-ended/non-double-ended iterators, comparisons, finite iterators, and custom iterator-like methods.

# Research: sources/rust-clippy/clippy_lints/src/infinite_iter.rs

## Purpose
`infinite_iter.rs` implements `INFINITE_ITER` and `MAYBE_INFINITE_ITER`. It warns when an expression consumes an iterator that Clippy can prove, or heuristically suspect, is infinite.

## Important APIs/data structures
`Finiteness` is the core lattice with `Finite`, `MaybeInfinite`, and `Infinite`, plus `and` and `or` combinators. `Heuristic` describes how iterator adaptors inherit finiteness. `HEURISTICS`, `POSSIBLY_COMPLETING_METHODS`, and `COMPLETING_METHODS` encode method names and arities.

## Control flow
`check_expr` calls `complete_infinite_iter`; `Infinite` maps to correctness lint and `MaybeInfinite` maps to pedantic lint. `is_infinite` recognizes sources and adaptors: `iter::repeat`, open-ended ranges, `cycle`, `map`, `zip`, `chain`, `take_while`, `scan`, and others. `complete_infinite_iter` only reports when a terminal operation may or must exhaust the iterator, including collection into standard containers, `last` on non-double-ended iterators, completing consumers, and comparison expressions involving infinite computations.

## Dependencies
The lint depends on HIR method/call analysis, diagnostic item lookup, `higher::Range`, trait implementation checks, and symbol tables.

## Integration points
`lib.rs` registers it as a late pass. It is heuristic and independent of deeper control-flow or data-flow analysis, making it cheap enough to run over all expressions.

## Risks
Method lists can become stale as iterator APIs grow. It cannot reason about user-defined iterator adaptors, conditions inside closures, or semantic termination outside recognized consumers. False positives are possible for possibly completing methods.

## Test/build signals
Tests should cover each heuristic family, terminal consumers, `collect` target filtering, `last` with double-ended iterators, open ranges, `iter::repeat`, and closure cases. Build risks include HIR closure shape and trait diagnostic item changes.

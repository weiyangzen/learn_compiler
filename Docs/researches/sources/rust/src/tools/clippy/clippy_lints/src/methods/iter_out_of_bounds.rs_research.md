# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_out_of_bounds.rs

## Purpose
Warns when `.skip(n)` or `.take(n)` uses a constant count larger than the statically known iterator length.

## Important APIs/Data Structures
`check_skip` and `check_take` are public entry points, both delegating to a private `check`. `get_iterator_length` extracts lengths for `ArrayIntoIter`, slice iterators over arrays or vector literals, `iter::empty`, and `iter::once`.

## Control Flow
The private `check` confirms the method belongs to `Iterator`, extracts the receiver iterator length, extracts the integer count argument, and lints when `count > len`. The message and note differ for `skip` and `take`.

## Dependencies
Uses `clippy_utils` diagnostics, HIR vector argument parsing, initializer peeling, constant-like literal extraction, and diagnostic item names. Type inspection handles ADTs, arrays, const generics, and slice iterators.

## Integration Points
The method lint dispatcher calls `check_skip` for `skip` and `check_take` for `take`. Emits `ITER_OUT_OF_BOUNDS`.

## Risks
The lint only handles lengths and counts it can prove locally. It intentionally avoids equal counts, because `skip(len)` and `take(len)` are boundary cases with different usefulness.

## Test/Build Signals
Tests should include array `IntoIter`, array `.iter()`, vector literals, repeat vector forms, `empty`, `once`, nonliteral counts, and both `skip` and `take`.

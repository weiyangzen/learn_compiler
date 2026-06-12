# Research: sources/meson/mesonbuild/interpreter/primitives/range.py

## Purpose
`range.py` implements Meson DSL range iteration through `RangeHolder`. It wraps Python `range` objects for `foreach`, indexing, and size queries.

## Important APIs/Data Structures
- `RangeHolder(MesonInterpreterObject, IterableObject)` stores a Python `range`.
- `op_index()` returns an indexed range value or raises a Meson `InvalidArguments` error.
- `iter_tuple_size()` returns `None`, meaning each iteration yields one value.
- `iter_self()` and `size()` expose range traversal and length.

## Control Flow
Callers construct `RangeHolder` with `start`, `stop`, `step`, and `subproject`. `foreach` uses the iterable interface to assign one variable per iteration. Index expressions call `op_index()`.

## Dependencies
- `interpreterbase` object, iterable, operator, and exception helpers.
- `SubProject` typing from `mesonlib`.

## Integration Points
- The interpreter's range-producing functions or methods can return this object directly without using `ObjectHolder`.
- `InterpreterBase.evaluate_foreach()` depends on this file's iterable contract.

## Risks
- A zero step would be rejected by Python `range()` at construction time, so constructors must validate or allow Python to raise.
- Index errors are normalized to `InvalidArguments`, but construction errors are not handled in this file.

## Test/Build Signals
- DSL tests should cover range iteration, range length, positive and negative indexing, out-of-bounds errors, and invalid step handling at the creator call site.

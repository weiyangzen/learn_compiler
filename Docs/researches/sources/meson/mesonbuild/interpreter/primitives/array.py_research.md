# Research: sources/meson/mesonbuild/interpreter/primitives/array.py

## Purpose
`array.py` implements Meson DSL array behavior by wrapping Python lists in `ArrayHolder`. It supplies list methods, list operators, iteration support for `foreach`, and bounds-checked indexing.

## Important APIs/Data Structures
- `ArrayHolder(ObjectHolder[list], IterableObject)` is the interpreter wrapper for arrays.
- `TRIVIAL_OPERATORS` handles equality, inequality, `in`, and `not in`.
- `contains_method()` recursively searches nested arrays.
- `length_method()`, `get_method()`, `slice_method()`, and `flatten_method()` implement public array methods.
- `op_plus()` concatenates arrays and supports legacy scalar append behavior.
- `op_index()` implements `array[index]`.

## Control Flow
`InterpreterBase` holderifies Python lists as `ArrayHolder`. Method calls are validated by decorators, preserving nested arguments where `noArgsFlattening` is required. `contains()` performs a depth-first recursive search; `get()` checks negative and positive bounds and returns an optional fallback; `slice()` validates ambiguous single-bound usage and zero step.

Operators route through `InterpreterObject.operator_call()`. `op_plus()` emits a feature notice when a non-list right operand is accepted outside `+=`, then coerces it to a one-element list.

## Dependencies
- `interpreterbase` object, operator, decorator, feature, and exception helpers.
- `PlusAssignmentNode` to distinguish `+=` from ordinary `+` for legacy scalar addition notices.

## Integration Points
- `foreach` consumes `iter_self()`, `iter_tuple_size()`, and `size()`.
- Array literals are created in `InterpreterBase.evaluate_arraystatement()`.
- Build-file methods use arrays extensively, with decorators deciding whether nested arrays are flattened before reaching this holder.

## Risks
- Recursive `contains()` can be expensive or recurse deeply on heavily nested lists.
- Legacy scalar `+` compatibility can mask type mistakes.
- `slice()` is gated as a new feature and rejects a single positional bound as ambiguous.
- Returned lists are raw values that must be holderified by the caller before further interpreter use.

## Test/Build Signals
- DSL tests should cover array literals, `contains()`, `get()` fallback and bounds errors, slicing, flattening, `+`, `+=`, indexing, and `foreach`.
- Feature-version tests should verify notices for `array.slice`, `array.flatten`, and scalar array plus behavior.

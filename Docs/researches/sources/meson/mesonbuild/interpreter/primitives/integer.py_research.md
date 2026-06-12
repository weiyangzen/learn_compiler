# Research: sources/meson/mesonbuild/interpreter/primitives/integer.py

## Purpose
`integer.py` implements Meson DSL integer behavior by wrapping Python integers in `IntegerHolder`. It supplies arithmetic and comparison operators, parity checks, string conversion, and checked integer division/modulo.

## Important APIs/Data Structures
- `IntegerHolder(ObjectHolder[int])` is the interpreter wrapper for integers.
- `TRIVIAL_OPERATORS` handles unary minus, addition, subtraction, multiplication, and comparisons.
- `operator_call()` emits a broken-feature warning when bool values are used as integer operands.
- `is_even_method()` and `is_odd_method()` expose parity checks.
- `to_string_method()` supports zero-fill through the `fill` keyword.
- `op_div()` and `op_mod()` implement integer division and modulo with divide-by-zero checks.

## Control Flow
Number AST nodes are holderified by `InterpreterBase`. Arithmetic nodes call the appropriate `MesonOperator`; division and modulo use explicit methods to validate zero divisors. Method calls are decorator-validated, including the `fill` keyword default for `to_string()`.

## Dependencies
- `interpreterbase` holder, operator, decorators, feature warning, and `InvalidArguments`.

## Integration Points
- Arithmetic, comparison, indexing bounds, keyword values, and generated file metadata all use this primitive holder.
- Boolean/int leakage is monitored here because Python's type hierarchy would otherwise allow accidental bool arithmetic.

## Risks
- Integer division is floor division, matching Python `//`, which matters for negative values.
- Bool operands trigger compatibility warnings and should not be relied on.
- `to_string(fill:)` is feature-gated and zero-fills via `str.zfill()`.

## Test/Build Signals
- DSL arithmetic tests should cover all integer operators, negative operands, zero division and modulo errors, parity methods, `to_string(fill:)`, and bool operand warnings.

# Research: sources/meson/mesonbuild/interpreter/primitives/boolean.py

## Purpose
`boolean.py` implements Meson DSL boolean behavior by wrapping Python `bool` values in `BooleanHolder`. It defines truth evaluation, negation, equality, integer conversion, and string conversion.

## Important APIs/Data Structures
- `BooleanHolder(ObjectHolder[bool])` is the interpreter wrapper for booleans.
- `TRIVIAL_OPERATORS` handles `bool()`, `not`, equality, and inequality.
- `to_int_method()` maps `true` to `1` and `false` to `0`.
- `to_string_method()` returns default `true`/`false` strings or caller-provided true/false strings.

## Control Flow
Boolean AST nodes are holderified by `InterpreterBase`. Logical constructs call `operator_call(MesonOperator.BOOL)` or `MesonOperator.NOT`. Method calls are routed through `InterpreterObject.method_call()` and decorator validation.

`to_string()` accepts either no arguments or exactly two strings. Supplying only one of the two custom strings raises `InvalidArguments`.

## Dependencies
- `interpreterbase` method registration, operators, positional/keyword decorators, and `InvalidArguments`.

## Integration Points
- `if`, `and`, `or`, `not`, and ternary evaluation in `InterpreterBase` depend on boolean operators.
- String formatting helpers can stringify bools as Meson-style `true` or `false`.
- Type validators and DSL methods use bools throughout keyword arguments.

## Risks
- Python treats `bool` as a subclass of `int`, so integer operations must guard against accidental bool acceptance elsewhere.
- Partial custom `to_string()` arguments are rejected and must be handled by callers as user errors.

## Test/Build Signals
- Interpreter tests should cover boolean literals, logical expressions, `to_int()`, default `to_string()`, custom `to_string()`, and the one-argument error.

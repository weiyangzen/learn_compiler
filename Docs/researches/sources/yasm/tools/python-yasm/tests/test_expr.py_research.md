# Research: sources/yasm/tools/python-yasm/tests/test_expr.py

## Purpose
`test_expr.py` checks basic construction and extraction behavior for the Python `Expression` wrapper.

## Important APIs/Data Structures
- `TExpression` is a `unittest.TestCase` subclass registered with `add(TExpression)`.
- `Expression(operator.add, 1, 2)` and `Expression('+', 1, 2)` exercise alternate constructor forms.
- `get_intnum()`, `extract_segoff()`, and `extract_wrt()` are the binding APIs under test.

## Control Flow
`test_create()` constructs two addition expressions and compares integer extraction. `test_extract()` constructs a division expression, asserts integer result `3`, and verifies segment-offset and WRT extraction raise `ValueError` for an ordinary arithmetic expression.

## Dependencies
It depends on Python `operator`, the local test harness, and the compiled `yasm.Expression` type.

## Integration Points
The suite is imported by `tests/__init__.py` and selected by class name `TExpression` when `python_test.sh` is given explicit test names.

## Risks
`test_create()` compares `e1.get_intnum()` to itself, so it does not actually compare the operator-object constructor to the string-operator constructor. The tests cover only a narrow set of expression operations and exception cases.

## Test/Build Signals
Passing this suite indicates arithmetic expression creation, integer evaluation, and invalid extraction errors work at least for simple constants. Failures often indicate binding constructor dispatch or exception translation problems.

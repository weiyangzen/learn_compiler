# Research: sources/yasm/tools/python-yasm/tests/test_intnum.py

## Purpose
`test_intnum.py` validates core Python behavior of Yasm's arbitrary-width integer wrapper `IntNum`.

## Important APIs/Data Structures
- `TIntNum.legal_values` covers signed values from small integers through 127-bit bounds.
- `TIntNum.overflow_values` covers values outside the accepted range.
- Tests exercise `int()`, `long()`, constructor overflow, division exceptions, xor/in-place xor, rich comparison, and `abs()`.

## Control Flow
The suite loops over boundary values for conversion and overflow checks, then tests individual arithmetic and comparison operations. `test_exceptions()` intentionally triggers divide-by-zero, performs a successful division to ensure exception state is cleared, and checks the error message.

## Dependencies
It depends on the compiled `yasm.IntNum` type and Python 2 numeric APIs such as `long` and `__div__`.

## Integration Points
The class is registered with `add(TIntNum)` and run through the package-level harness. It is one of the binding smoke tests enabled by `python_test.sh`.

## Risks
String construction tests are stubs (`pass`), so parsing bases and NASM-style numeric strings are not covered. Python 3 would fail on `long` and old exception syntax elsewhere before these semantics are tested.

## Test/Build Signals
Passing this suite is a strong signal for numeric conversion, overflow boundaries, arithmetic operator wiring, and exception translation in the binding layer.

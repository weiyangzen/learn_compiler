# Research: sources/meson/mesonbuild/interpreterbase/operator.py

## Purpose
`operator.py` defines Meson's internal operator enum and a fast string-to-enum mapping used by the interpreter.

## Important APIs/Data Structures
- `MesonOperator` enumerates arithmetic, unary, logical, boolean, comparison, membership, and indexing operators.
- `MAPPING` maps operator token strings to enum values for parser/evaluator dispatch.

## Control Flow
The module has no dynamic control flow beyond enum and mapping creation. `InterpreterBase` uses `MAPPING` when evaluating parser operation strings, and `InterpreterObject.operator_call()` uses `MesonOperator` values to dispatch holder methods.

## Dependencies
- Python `Enum` and typing support.

## Integration Points
- Primitive holders register operator handlers against `MesonOperator`.
- `InterpreterBase.evaluate_comparison()`, `evaluate_arithmeticstatement()`, logical evaluation, unary minus, and indexing use these enum values.
- `baseobjects.py` defines default equality and inequality behavior against this enum.

## Risks
- Adding a new parser operator requires updating this enum, `MAPPING`, and relevant holder implementations.
- The comment notes direct mapping lookup is performance-sensitive; replacing it with slower construction could affect large build-file evaluation.

## Test/Build Signals
- Interpreter expression tests cover every operator token and unsupported-operator diagnostic.
- Import tests should verify `MAPPING` contains all enum values.

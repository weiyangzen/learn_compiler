# Research: sources/meson/mesonbuild/interpreterbase/_unholder.py

## Purpose
`_unholder.py` converts interpreter wrapper objects back into raw Meson values before function and method implementations receive arguments. It enforces the invariant that holdable Python/Meson values must pass through an `ObjectHolder`.

## Important APIs/Data Structures
- `_unholder(obj)` accepts an `InterpreterObject` and returns a `TYPE_var`.
- `ObjectHolder` values unwrap to their `held_object`.
- `MesonInterpreterObject` values pass through directly.
- Bare `HoldableObject` and unsupported `InterpreterObject` values raise diagnostics.

## Control Flow
`InterpreterBase._unholder_args()` and argument reduction call `_unholder()` after AST expressions are evaluated. The function dispatches by runtime type, returning raw values for holders, passing true interpreter objects through, and raising bugs or user-facing invalid-argument errors for impossible or invalid states.

## Dependencies
- `baseobjects` for interpreter object and holder types.
- `InvalidArguments` for user-facing invalid pass-through.
- `mesonlib.HoldableObject` and `MesonBugException` for invariant checks.

## Integration Points
- Every function call, method call, array literal, dictionary literal, comparison, arithmetic operation, index expression, and default `kwargs` expansion can pass through this unwrapping boundary.
- Decorators and primitive methods assume they receive unheld raw values after this conversion.

## Risks
- Returning a raw `InterpreterObject` that is not a `MesonInterpreterObject` is rejected, so new object classes must inherit the right base.
- Bare `HoldableObject` values indicate a holder-map bug and are treated as internal errors.
- Incorrect unholding can expose implementation wrappers to user-facing DSL functions.

## Test/Build Signals
- Interpreter call tests indirectly cover unholding for primitives, build objects, disablers, and interpreter objects.
- Internal tests should catch accidental returns of `ObjectHolder` from function implementations.

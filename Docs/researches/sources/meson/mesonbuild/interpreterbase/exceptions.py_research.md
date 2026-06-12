# Research: sources/meson/mesonbuild/interpreterbase/exceptions.py

## Purpose
`exceptions.py` defines the interpreter-specific exception hierarchy and control-flow sentinels used by Meson's DSL evaluator.

## Important APIs/Data Structures
- `InterpreterException` extends `MesonException`.
- `InvalidCode` represents syntactically valid but semantically invalid DSL code.
- `InvalidArguments` represents invalid function, method, operator, or keyword arguments.
- `SubdirDoneRequest`, `ContinueRequest`, and `BreakRequest` inherit `BaseException` and model interpreter control flow.

## Control Flow
Most interpreter errors raise `InvalidCode` or `InvalidArguments`, which can carry location metadata added by `InterpreterBase.evaluate_codeblock()`. Loop and subdir control signals intentionally inherit from `BaseException` so broad `Exception` handlers do not accidentally swallow them.

## Dependencies
- `MesonException` from `mesonlib`.

## Integration Points
- `InterpreterBase` catches `SubdirDoneRequest` around root and subdir evaluation and catches loop signals in `foreach`.
- Decorators, primitive holders, type-checking validators, and Meson built-in methods raise `InvalidArguments` and `InvalidCode`.
- Parser and logging layers rely on these exception classes for user-facing diagnostics.

## Risks
- Catching `BaseException` too broadly outside this file could intercept loop/subdir control flow incorrectly.
- Misclassifying an error as `InvalidCode` versus `InvalidArguments` changes user diagnostics and test expectations.

## Test/Build Signals
- Interpreter tests should assert exact errors for invalid statements, invalid calls, `break`, `continue`, and `subdir_done()` behavior.
- Location metadata tests indirectly validate that these exceptions accept dynamic file/line/column attributes from the evaluator.

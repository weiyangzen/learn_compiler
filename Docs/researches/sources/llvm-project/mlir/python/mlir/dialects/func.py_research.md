# Research: sources/llvm-project/mlir/python/mlir/dialects/func.py

## Purpose
Customizes generated Python bindings for the MLIR `func` dialect, adding ergonomic constructors for constants, functions, decorators, and calls.

## Important APIs/Data Structures
`ConstantOp.type`; replacement `FuncOp`; `FuncOp.from_py_func` exported as `func`; `CallOp` constructor overloads; `arg_attrs`/`res_attrs` accessors.

## Control Flow
Imports generated ops, registers replacement op classes, normalizes names/types/visibility to MLIR attributes, creates entry blocks when requested, and in the decorator path runs a Python function to build a body and optionally infer return types.

## Dependencies
`_func_ops_gen`, `_Dialect`, MLIR IR classes, `_ods_common` context/result helpers, `inspect`, and typing utilities.

## Integration Points
Public construction surface for `func.func`, `func.call`, and decorator-driven function IR; integrates with insertion points and symbol references.

## Risks
Implicit return inference only suits simple single-block functions; recursive calls through the wrapper are unsupported; some attribute properties directly index optional attributes.

## Test/Build Signals
Import generated bindings, construct external/body functions, exercise decorator return inference, and test all `CallOp` constructor forms.

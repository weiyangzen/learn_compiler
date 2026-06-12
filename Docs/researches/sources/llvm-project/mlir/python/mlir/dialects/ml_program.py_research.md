# Research: sources/llvm-project/mlir/python/mlir/dialects/ml_program.py

## Purpose
Customizes ML Program `FuncOp` bindings with function-like Python constructors and accessors.

## Important APIs/Data Structures
Replacement `FuncOp`, `add_entry_block`, `body`, `type`, `name`, `arg_attrs`, `result_attrs`, and `arguments`.

## Control Flow
Normalizes name/type/visibility attributes, calls generated constructor, and optionally builds an entry block and runs a body builder.

## Dependencies
`_ml_program_ops_gen`, MLIR IR classes, and ODS registration helpers.

## Integration Points
High-level Python construction surface for ML Program functions.

## Risks
Some properties directly index optional attributes; unlike `func.py`, missing `arg_attrs` are not synthesized.

## Test/Build Signals
Construct external/body functions, tuple signatures, visibility, and arg/result attributes.

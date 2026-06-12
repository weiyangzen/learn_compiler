# Research: sources/llvm-project/mlir/utils/jupyter/mlir_opt_kernel/kernel.py

## Purpose
This file implements a Jupyter kernel that executes MLIR cells by piping them through `mlir-opt` and returning MLIR output to the notebook.

## Important APIs/Data Structures
`MlirOptKernel` subclasses `ipykernel.kernelbase.Kernel` and defines Jupyter language metadata. `_get_executable()` resolves `MLIR_OPT_EXECUTABLE` or searches `PATH` for `mlir-opt`. The instance field `_` stores the previous successful MLIR output for later cell reuse.

## Control Flow
`do_execute()` returns success for empty cells, otherwise writes code to a temporary file, runs `mlir-opt --color <file> -o -`, captures stdout/stderr, normalizes the temp filename to `<<input>>`, and publishes either an error response or an `execute_result`. A cell ending with newline plus `_` substitutes the previous output.

## Dependencies
Uses `ipykernel`, Python `subprocess`, `tempfile`, `traceback`, and filesystem/process APIs. Runtime execution depends on `mlir-opt`.

## Integration Points
Launched by `__main__.py` and advertised by `kernel.json`. Notebook clients receive MIME `text/x-mlir` and stdout/stderr streams.

## Risks
Temporary file cleanup assumes `inputmlir` exists if an exception is raised inside `run()`. The `_` substitution is simple suffix matching. `--color` may emit ANSI codes into notebook output. The executable path is cached after first resolution.

## Test/Build Signals
Smoke tests should cover executable discovery, empty cells, successful MLIR, failing MLIR, previous-output reuse, and silent execution. Notebook integration requires ipykernel and `mlir-opt`.

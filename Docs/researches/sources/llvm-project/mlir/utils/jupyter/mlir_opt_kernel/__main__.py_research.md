# Research: sources/llvm-project/mlir/utils/jupyter/mlir_opt_kernel/__main__.py

## Purpose
This module is the executable entry point for the Jupyter MLIR kernel when launched with `python3 -m mlir_opt_kernel`.

## Important APIs/Data Structures
It imports `IPKernelApp` from `ipykernel.kernelapp` and `MlirOptKernel` from the local `kernel.py`. There are no local classes or helper functions.

## Control Flow
At module import/execution time it calls `IPKernelApp.launch_instance(kernel_class=MlirOptKernel)`, handing all kernel lifecycle management to ipykernel.

## Dependencies
Requires `ipykernel` and the local `MlirOptKernel` class. The runtime kernel then depends on an `mlir-opt` executable.

## Integration Points
Referenced by the kernelspec `argv` in `assets/kernel.json`, which passes the Jupyter connection file with `-f {connection_file}`.

## Risks
Because the launch call is top-level, importing this module for inspection would attempt to launch a kernel. It assumes the package is importable on the Python path used by Jupyter.

## Test/Build Signals
The main build signal is successful kernelspec launch through Jupyter. A packaging smoke test can run `python3 -m mlir_opt_kernel --help` only if ipykernel handles that mode without starting a full session.

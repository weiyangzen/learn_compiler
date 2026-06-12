# Research: sources/llvm-project/mlir/utils/jupyter/mlir_opt_kernel/assets/kernel.json

## Purpose
This kernelspec describes how Jupyter should launch and display the MLIR `mlir-opt` kernel.

## Important APIs/Data Structures
`argv` launches `python3 -m mlir_opt_kernel -f {connection_file}`. Metadata declares `display_name` as `MlirOpt`, language as `mlir`, CodeMirror mode as `mlir`, MIME type `text/x-mlir`, file extension `.mlir`, and a text Pygments lexer.

## Control Flow
The file is declarative. Jupyter reads it after installation and uses the `argv` array to start the Python kernel process.

## Dependencies
Requires Python 3, an importable `mlir_opt_kernel` package, ipykernel, and an `mlir-opt` executable discoverable by the kernel at runtime.

## Integration Points
Installed by `KernelSpecManager().install_kernel_spec()` in `install.py`. The `language_info` aligns with the runtime metadata in `kernel.py`.

## Risks
The hardcoded `python3` may not be the same interpreter used to install the package. `pygments_lexer` is set to `text`, so rich highlighting is not enabled from this spec alone.

## Test/Build Signals
`jupyter kernelspec list` should show the installed `mlir` spec. Launching a notebook with this kernel is the primary integration check.

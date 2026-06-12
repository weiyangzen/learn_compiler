# Research: sources/llvm-project/mlir/utils/jupyter/mlir_opt_kernel/install.py

## Purpose
This installer registers the MLIR Jupyter kernelspec from the package's `assets` directory.

## Important APIs/Data Structures
`install_my_kernel_spec(user=True, prefix=None)` calls `KernelSpecManager().install_kernel_spec(...)` with kernel name `mlir`. `_is_root()` detects root installs on POSIX systems. `main(argv=None)` parses `--user` and `--prefix`.

## Control Flow
The CLI parses mutually exclusive install location options, defaults to user install when not root, and delegates to `install_my_kernel_spec`. Running the file directly calls `main()`.

## Dependencies
Uses standard `os` and `argparse`, plus `jupyter_client.kernelspec.KernelSpecManager`.

## Integration Points
Connects package assets (`kernel.json`, `kernel.js`) to a Jupyter installation. The installed spec launches `__main__.py`.

## Risks
Root detection falls back to non-root on platforms without `os.geteuid`. The code does not validate that the target Python environment can import `mlir_opt_kernel` after installation.

## Test/Build Signals
Run the installer with `--user` or `--prefix`, then verify `jupyter kernelspec list` and launch a notebook. Packaging tests should confirm the assets directory is included.

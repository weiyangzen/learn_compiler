# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/python/tools/lit.local.cfg

## Purpose
This lit config marks the SM90 Python tools directory as helper code rather than runnable tests.

## Important APIs/Data Structures
It sets `config.unsupported = True`.

## Control Flow
Lit marks all files in the directory unsupported during discovery.

## Dependencies
It depends only on lit's `config` object.

## Integration Points
The neighboring SM90 Python test imports helper modules from this directory, while lit avoids executing the helpers directly.

## Risks
Any future runnable tests placed under `tools` will be skipped until this gate is changed.

## Test/Build Signals
The directory is skipped/unsupported in lit output.

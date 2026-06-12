# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/tools/lit.local.cfg

## Purpose
This lit config marks the SparseTensor Python `tools` directory as support code rather than runnable tests.

## Important APIs/Data Structures
It sets `config.unsupported = True`.

## Control Flow
Lit marks all files in this tools directory unsupported during discovery.

## Dependencies
It depends only on lit's `config` object.

## Integration Points
Neighboring SparseTensor Python tests import `tools.sparsifier`, while lit avoids executing the helper module itself.

## Risks
Any future tests placed under this directory will be skipped unless this local config is changed.

## Test/Build Signals
The directory should appear as unsupported/non-runnable support files in lit.

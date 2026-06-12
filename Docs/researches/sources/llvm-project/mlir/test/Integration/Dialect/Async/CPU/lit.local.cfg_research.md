# Research: sources/llvm-project/mlir/test/Integration/Dialect/Async/CPU/lit.local.cfg

## Purpose
This lit config disables Async CPU integration tests on Windows because the platform lacks `aligned_alloc`.

## Important APIs/Data Structures
It imports Python `sys` and checks `sys.platform`.

## Control Flow
When `sys.platform == "win32"`, it sets `config.unsupported = True`.

## Dependencies
It depends on lit's `config` object and Python platform detection.

## Integration Points
The file guards Async CPU integration tests that rely on allocation APIs unavailable on Windows.

## Risks
The check is coarse and skips all tests in the directory on Windows, including any future tests that might not need `aligned_alloc`.

## Test/Build Signals
The directory is unsupported on win32 and eligible elsewhere.

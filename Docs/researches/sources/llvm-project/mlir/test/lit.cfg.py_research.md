# Research: sources/llvm-project/mlir/test/lit.cfg.py

## Purpose
Root lit configuration for the MLIR test suite.

## Important APIs/Data Structures
Configures `lit.formats.ShTest`, suffixes, source/exec roots, substitutions, runtime/tool substitution helpers, available features, and environment variables such as `FILECHECK_OPTS` and `PYTHONPATH`.

## Control Flow
The script decides shell mode, registers substitutions and tools, locates runtime libraries, handles ASan Python/runtime setup, adds feature flags from build configuration, and probes host JIT support via `mlir-runner`.

## Dependencies
Depends on Python `os`, `platform`, `re`, `shutil`, `subprocess`, `tempfile`, lit modules, and CMake-provided `config` values.

## Integration Points
All MLIR lit tests inherit this configuration unless overridden by local cfg files.

## Risks
Tool substitution or feature-probe drift can skip or mis-run large test groups; sanitizer-specific Python handling is platform-sensitive.

## Test/Build Signals
The signal is lit discovery/execution itself: suffix recognition, substituted tools like `mlir-opt`, and feature gates such as `host-supports-jit`, `asserts`, or runner runtime availability.

Source length: 397 lines.

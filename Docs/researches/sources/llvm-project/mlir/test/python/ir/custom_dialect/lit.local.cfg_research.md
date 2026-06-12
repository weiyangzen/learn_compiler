# Research: sources/llvm-project/mlir/test/python/ir/custom_dialect/lit.local.cfg

## Purpose
This lit configuration prevents helper files in the `custom_dialect` directory from being treated as standalone tests.

## Important APIs/Data Structures
The file uses lit's `config.excludes` set and adds `__init__.py` and `custom.py`.

## Control Flow
Lit reads this configuration while discovering tests in the directory. Both helper filenames are added to the exclusion set before test enumeration executes them.

## Dependencies
It depends on LLVM lit providing the `config` object. It also assumes the neighboring Python files are helper modules, not executable test cases.

## Integration Points
This config supports the dialect-loading tests by keeping importable helper modules available while avoiding accidental direct execution by the test runner.

## Risks
If the exclusions are removed, lit may try to execute files that have no `RUN` lines or only import-time side effects. If extra helper files are added, they may need matching exclusions.

## Test/Build Signals
The signal is lit discovery behavior: this directory contributes helper modules but no direct test runs for the excluded files.

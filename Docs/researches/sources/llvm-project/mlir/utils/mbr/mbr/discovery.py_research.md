# Research: sources/llvm-project/mlir/utils/mbr/mbr/discovery.py

## Purpose
This module discovers Python benchmark modules and benchmark functions using configurable filename and function prefixes.

## Important APIs/Data Structures
`discover_benchmark_modules(top_level_path)` yields imported modules found by prefix. `get_benchmark_functions(module, benchmark_function_name=None)` yields functions whose names start with the configured benchmark prefix, optionally filtering to one exact function name.

## Control Flow
Discovery reads `config.ini` next to the module, defaults file/function prefixes to `benchmark_`, treats a matching `.py` path as a single module, otherwise recursively searches a directory, temporarily appends each benchmark directory to `sys.path`, imports by filename stem, yields the module, then pops the path.

## Dependencies
Uses `configparser`, `importlib`, `os`, `pathlib`, `re`, `sys`, and `types`.

## Integration Points
Called by `mbr/main.py` to find benchmark functions before compilation and execution. Benchmarks are ordinary Python modules found by filesystem path.

## Risks
Importing by module basename can collide with already-imported modules of the same name. The regex for a specific file uses `.*.py` where the dot is not escaped. `sys.path` mutation is temporary but global during import.

## Test/Build Signals
Tests should cover directory discovery, single-file discovery, prefix configuration, exact `::function` filtering, and duplicate module name behavior.

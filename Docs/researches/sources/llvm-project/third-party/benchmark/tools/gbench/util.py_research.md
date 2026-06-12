# Research: sources/llvm-project/third-party/benchmark/tools/gbench/util.py

## Purpose
This module provides utility functions for classifying benchmark inputs, loading JSON results, running benchmark executables, filtering loaded results, and sorting benchmark rows.

## Important APIs/data structures
Input type constants are `IT_Invalid`, `IT_JSON`, and `IT_Executable`. Main APIs include `is_executable_file`, `is_json_file`, `classify_input_file`, `check_input_file`, `find_benchmark_flag`, `remove_benchmark_flags`, `load_benchmark_results`, `sort_benchmark_results`, `run_benchmark`, and `run_or_load_benchmark`.

## Control flow
Input classification checks path existence, file status, executable magic bytes, then JSON validity. Loading parses JSON, validates `context.json_schema_version == 1` when present, and optionally filters benchmarks with a Python regex. Running an executable injects a temporary `--benchmark_out` path if needed, calls the process, then loads JSON output. Sorting applies stable sorts from inner keys to outer keys.

## Dependencies
It depends on Python `json`, `os`, `re`, `subprocess`, `sys`, and `tempfile`. Executable detection depends on platform-specific magic bytes for Mach-O, PE, and ELF.

## Integration points
`compare.py` uses this module for all input loading/running and flag handling. `report.py` tests import `util.sort_benchmark_results` to validate deterministic benchmark ordering with `test4_run.json`.

## Risks
JSON detection catches `BaseException`, which can hide unexpected failures during probing. The Python regex filter may not exactly match the C++ benchmark regex implementation. Running executables with a user-specified `--benchmark_out` can overwrite files, a risk surfaced by `compare.py`.

## Test/build signals
Passing comparison-tool tests show sorting and loading behavior remain compatible with report generation. Functional runs should classify JSON/executable files correctly and exit on invalid inputs or nonzero benchmark subprocess status.

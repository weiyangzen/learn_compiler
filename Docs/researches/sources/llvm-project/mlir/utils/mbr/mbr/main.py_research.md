# Research: sources/llvm-project/mlir/utils/mbr/mbr/main.py

## Purpose
This file contains the MBR benchmark runner's top-level function. It discovers benchmarks, optionally compiles them, runs measurements until stopping criteria are met, and returns JSON-like benchmark dictionaries.

## Important APIs/Data Structures
`main(top_level_path, stop_on_error)` is the central API. Benchmark functions are expected to return `(compiler, runner)`. The result list contains dictionaries with `name`, `compile_time`, and `execution_time`.

## Control Flow
The input path may include `::benchmark_function`. The function validates path existence, discovers modules/functions, obtains compiler and runner callables, times compilation when present, repeatedly calls the runner until `has_enough_measurements()` returns true, validates integer nanosecond measurements, converts them to seconds, and appends result dictionaries.

## Dependencies
Uses `os`, `sys`, `time`, `numpy`, plus local `discovery` and `stats` modules imported as unqualified module names.

## Integration Points
Exposed by `setup.py` as console command `mbr = mbr.main:main`, though this function signature is not directly CLI-argument compatible without an adapter. Integrates with benchmark modules discovered from user paths.

## Risks
Unqualified imports require the package directory to be on `sys.path` in a particular way. The console entry point points at a function requiring arguments, so direct invocation may fail unless a wrapper supplies them. `np.append` in a loop can be inefficient for many measurements.

## Test/Build Signals
Unit tests should include successful benchmark runs, compiler errors, runner errors, `stop_on_error` modes, non-integer measurements, and path/function filtering.

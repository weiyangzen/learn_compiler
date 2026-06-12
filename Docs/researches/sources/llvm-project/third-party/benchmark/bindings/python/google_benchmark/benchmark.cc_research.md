# Research: sources/llvm-project/third-party/benchmark/bindings/python/google_benchmark/benchmark.cc

## Purpose

`benchmark.cc` implements the nanobind extension module `_benchmark` that exposes core Google Benchmark C++ APIs to Python.

## Important APIs and Data Structures

Exports include `Initialize`, `RegisterBenchmark`, `RunSpecifiedBenchmarks`, `ClearRegisteredBenchmarks`, enums `TimeUnit` and `BigO`, class `Benchmark`, class `Counter` with flags and `OneK`, `UserCounters`, and class `State` with timing, counters, ranges, labels, and iteration properties.

## Control Flow

`Initialize()` converts Python argv strings to mutable C pointers, keeps argv[0] alive statically, calls `benchmark::Initialize`, and returns remaining arguments. `RegisterBenchmark()` wraps a Python callable in a C++ benchmark lambda. `NB_MODULE` binds enums, builder methods, counter types, state methods/properties, and module-level functions.

## Dependencies

It depends on `benchmark/benchmark.h`, nanobind core/operators/STL bindings, and the Google Benchmark C++ library.

## Integration Points

It is the compiled backend consumed by `google_benchmark/__init__.py` and Python benchmark users.

## Risks

Callback lifetime and GIL behavior depend on nanobind's callable handling. Return policies must avoid deleting benchmark builder pointers owned by the C++ registry. `Initialize()` assumes non-empty argv.

## Test and Build Signals

Signals include successful extension compilation, Python imports, registration of Python callbacks, option builder calls returning usable references, and benchmark runs updating state/counters correctly.

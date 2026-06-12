# Research: sources/llvm-project/third-party/benchmark/bindings/python/google_benchmark/__init__.py

## Purpose

`__init__.py` exposes the Python API for Google Benchmark, wrapping the compiled `_benchmark` extension in decorator-friendly registration and option helpers.

## Important APIs and Data Structures

Public APIs include `register()`, `option`, `main()`, `initialize`, `run_benchmarks`, `Counter`, `State`, time units, complexity constants, and `__version__`. Internal structures are `__OptionMaker` and its nested `Options` class, which records builder method calls before registration.

## Control Flow

Decorators build an `Options` object, `register()` creates a `_benchmark.RegisterBenchmark` builder, replays option builder calls in reverse decorator order, and returns the original function. `main()` delegates flag parsing to Abseil, initializes benchmark flags through the extension, and runs registered benchmarks. An `atexit` hook clears registrations.

## Dependencies

It depends on `absl.app`, `google_benchmark._benchmark`, and package metadata from `google_benchmark.version`.

## Integration Points

This is the user-facing Python layer over `benchmark.cc`'s nanobind module.

## Risks

Decorator ordering is significant. The API assumes benchmark callbacks accept a `State` pointer and that Abseil flag parsing cooperates with benchmark's flag initialization.

## Test and Build Signals

Signals include importing `google_benchmark`, registering decorated Python functions, options chaining correctly, command-line flags parsing, and `benchmark.main()` running/clearing registered benchmarks.

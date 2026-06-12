# Research: sources/rust/src/tools/test-float-parse/src/lib.rs

## Purpose

This is the core library for the float parsing test tool. It registers generators for supported float types, filters tests from CLI input, runs validations in parallel, updates UI progress, and returns an exit code based on failures or early stops.

## Important APIs and Data Structures

Important APIs and data structures include `Config`, `run`, `register_tests`, `register_float`, `TestInfo`, `CheckFailure`, `Completed`, `EarlyExit`, `test_runner`, constants such as `DEFAULT_MAX_FAILURES`, `HUGE_TEST_CUTOFF`, and `SEED`, plus the nested `gen_` module list.

## Control Flow

`run` configures Rayon, registers tests, validates include/exclude filters, skips huge tests when requested, and launches tests. `register_float` adds all generator types for `f16` when available, `f32`, and `f64`. `launch_tests` creates progress bars and invokes each generator runner. `test_runner` consumes generator contexts in parallel, renders strings, calls `validate`, records failures, and exits early on timeout or max failures.

## Dependencies

Dependencies are `rand`, `rayon`, standard atomics and timing, the crate's `traits`, `ui`, and `validate` modules, and unstable float feature gates for reliable f16 support. It also relies on each generator's `Generator<F>` implementation having accurate totals.

## Integration Points

It integrates the CLI binary with all generator modules and the rational validator. It is the central coordination point between deterministic input generation, parse correctness checks, progress display, and process exit status.

## Risks

Risks include global Rayon pool initialization panicking if another global pool already exists, thread starvation from huge tests, inaccurate `total_tests` causing warnings, and an off-by-one-looking max-failure check where the fetched pre-increment count is compared to the limit. The constant name `MAX_BITS_FOR_EXHAUUSTIVE` is misspelled but consistently used.

## Test and Build Signals

Signals are `test-float-parse --list`, filtered runs, `--skip-huge`, unit tests for the validator, and successful release-mode execution. Debug mode intentionally warns and sleeps because full runs are expensive.

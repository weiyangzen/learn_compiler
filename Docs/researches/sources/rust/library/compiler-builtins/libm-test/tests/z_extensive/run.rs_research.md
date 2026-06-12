# Research: sources/rust/library/compiler-builtins/libm-test/tests/z_extensive/run.rs

## Purpose

Implements high-iteration and exhaustive MPFR tests, especially exhaustive f16/f32 coverage where feasible and large sampled coverage for wider types.

## Important APIs/Data Structures

`run()` configures `libtest_mimic`, builds a Rayon global thread pool, registers tests, and exits with the runner result. `register_all_tests` and `register_single_test` create one ignored-or-enabled `Trial` per operation. `run_single_test` chunks spaced inputs, runs MPFR comparisons in parallel, and tracks progress with `Progress`. `Progress` wraps `indicatif::ProgressBar` and emits non-TTY progress lines.

## Control Flow

The runner parses libtest-style arguments, forces outer test threads to one, and sets Rayon parallelism to 1.5 times available CPUs. For each operation, it builds an extensive spaced `CheckCtx` and marks the trial ignored unless `LIBM_EXTENSIVE_TESTS` requests it. A running trial requires optimized builds, generates spaced cases, chunks them into 50k inputs, processes chunks in parallel with per-thread MPFR state, validates crate outputs, updates progress, and finally checks actual completed count against the expected total.

## Dependencies

The file depends on `libtest_mimic`, `rayon`, `indicatif`, `libm_test` generators, `MpOp`, `CheckOutput`, `TupleCall`, and `skip_extensive_test`. It is compiled through `main.rs` only when `build-mpfr` is enabled.

## Integration Points

This is the deepest integration of `run_cfg.rs`, `spaced.rs`, `mpfloat.rs`, and `test_traits.rs`. Environment variables select which generated operation trials run, while the same validation policy as ordinary MPFR tests decides pass/fail.

## Risks

The global Rayon pool can only be initialized once per process, so this binary assumes ownership. Extensive runs can be very long and must be release/optimized. Progress totals depend on generator count accuracy; a mismatch panics even if all comparisons passed.

## Test/Build Signals

Signals include ignored test names for unrequested extensive tests, release-mode panic if optimizations are disabled, live progress bars or periodic non-TTY progress lines, immediate stderr failure output per operation, and final count mismatch panics.

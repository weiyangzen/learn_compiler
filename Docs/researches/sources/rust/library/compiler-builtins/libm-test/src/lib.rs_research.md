# Research: sources/rust/library/compiler-builtins/libm-test/src/lib.rs

## Purpose

Defines the public facade for the `libm-test` crate. It wires modules, feature gates, public re-exports, environment helpers, and persistent test logging used by the comparison and extensive test suites.

## Important APIs/Data Structures

Exports include `f8`/`hf8`, numeric traits from `libm::support`, `FloatExt`, `linear_ints`, `logspace`, operation metadata and aliases from `op.rs`, precision controls, run configuration types, and test traits. `TestResult` standardizes `Result<T, anyhow::Error>`. `emulated()` and `ci()` are compile-time environment checks. `test_log` writes to stderr and to `target/test-log.txt` via a `LazyLock<Option<File>>`.

## Control Flow

At crate load/build time, cfg attributes enable `f16`/`f128` features when configured. Tests call helpers and re-exported traits directly from `libm_test`. The first call to `test_log` computes a target directory, opens `test-log.txt`, records run metadata such as arch, OS, bits, features, opt level, target features, and extensive iteration limit, then appends each message.

## Dependencies

The file depends on the listed internal modules `mpfloat`, `num`, `op`, `precision`, `run_cfg`, and `test_traits`, plus other local modules exposed but not researched here. It uses `std` facilities because this is a test crate, and it imports `libm::support` numeric traits for downstream tests.

## Integration Points

All listed test harnesses consume this facade. It is the integration point that lets generated tests say `libm_test::{CheckCtx, MathOp, TupleCall, CheckOutput}` without knowing internal module layout. `test_log` connects generator decisions to persistent diagnostics.

## Risks

The `option_env!` checks observe compile-time environment values, not runtime changes, which can surprise users expecting dynamic `CI` or `EMULATED` behavior. `test_log` unwraps file writes once logging is enabled, so target-directory permission problems can panic.

## Test/Build Signals

Build signals include cfg-controlled availability of `mpfloat`, f16, and f128. Runtime signals are `target/test-log.txt` entries and stderr output showing build features, target features, optimization level, and generator iteration counts.

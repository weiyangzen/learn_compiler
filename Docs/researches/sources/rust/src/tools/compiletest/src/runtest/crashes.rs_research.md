# Research: sources/rust/src/tools/compiletest/src/runtest/crashes.rs

## Purpose
This module implements the crash-test mode, where a test is expected to trigger an internal compiler error or abnormal compiler termination rather than ordinary diagnostic failure.

## Important APIs/Data Structures
- `TestCx::run_crash_test` is the mode entry point.
- It uses `compile_test(WillExecute::No, Emit::None)` and examines the compiler process status.
- The `COMPILETEST_VERBOSE_CRASHES` environment variable enables raw status/stdout/stderr/cmdline printing.

## Control Flow
The runner compiles the test without executing output. If verbose crash reporting is enabled, it writes process details to stderr. It considers success, exit code 0, and exit code 1 to mean the test no longer crashes as intended, and emits a fatal message asking maintainers to move or rename the now-fixed test.

## Dependencies
The module depends only on shared `Emit`, `TestCx`, and `WillExecute` plus `std::env` through fully qualified usage.

## Integration Points
It is dispatched by `TestMode::Crashes`. Central `make_compile_args` sets MIR dump directory behavior for crash tests so compiler crash artifacts can be captured.

## Risks
- The status heuristic treats ordinary failure code 1 as non-crash; platform-specific signal encoding must still map abnormal exits outside that range.
- The mode intentionally fails when a compiler bug is fixed, which is correct but can surprise automated triage.
- It does not compare stderr snapshots; the only expected behavior is crashing.

## Test/Build Signals
A passing crash test is a rustc process that exits abnormally, not with success or ordinary diagnostic failure. `COMPILETEST_VERBOSE_CRASHES=1` provides additional debugging signal for local investigation.

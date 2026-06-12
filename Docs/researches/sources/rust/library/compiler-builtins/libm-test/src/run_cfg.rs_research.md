# Research: sources/rust/library/compiler-builtins/libm-test/src/run_cfg.rs

## Purpose

Controls how many tests run, which extensive tests are enabled, and what argument ranges are safe or practical. It converts environment variables, target speed assumptions, operation metadata, and generator kind into concrete iteration counts.

## Important APIs/Data Structures

`EXTENSIVE_ENV` is `LIBM_EXTENSIVE_TESTS`; `EXTENSIVE_ITER_ENV` overrides extensive iteration limits. `CheckCtx` stores function identity, base name, basis, generator kind, extensive flag, ULP, and optional iteration override. `CheckBasis` and `GeneratorKind` enumerate comparison bases and generator classes. Public helpers include `extensive_max_iterations`, `iteration_count`, `int_range`, `check_point_count`, `check_near_count`, `skip_extensive_test`, and `bigint_fuzz_iteration_count`.

## Control Flow

A test constructs `CheckCtx::new`, which assigns names and default ULP. `iteration_count` builds `TestEnv` from operation metadata and compile/environment settings, starts from domain/random defaults, adjusts for slow platforms, MPFR availability, total input bits, argument count, FMA, known slow tests, optimization level, and explicit overrides, then converts total target work into per-argument counts. `int_range` constrains shifts and Bessel integer arguments.

## Dependencies

The file depends on the random seed constant for log messages, `BaseName`, `Group`, `Identifier`, `Ty`, and `test_log`. It also relies on compile-time cfgs emitted by the build configuration, especially `optimizations_enabled` and target architecture/vendor cfgs.

## Integration Points

All generators call into this module for counts or ranges. Extensive test registration uses `skip_extensive_test`. Big integer fuzzing uses `bigint_fuzz_iteration_count`. `lib.rs::test_log` records the resulting decisions for post-run diagnosis.

## Risks

Environment parsing panics on invalid iteration counts or unknown extensive test names. Counts are policy-sensitive: reducing too much lowers coverage, increasing too much can make CI or emulated targets impractical. Compile-time `CI`/`EMULATED` checks may differ from runtime expectations.

## Test/Build Signals

Signals include test-log entries for per-argument iteration counts, seed messages for random tests, and skip status in extensive tests. Debug builds intentionally shrink work to quick checks, so release builds are required for meaningful extensive coverage.

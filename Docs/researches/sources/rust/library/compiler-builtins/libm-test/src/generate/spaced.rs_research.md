# Research: sources/rust/library/compiler-builtins/libm-test/src/generate/spaced.rs

## Purpose

Generates broad domain sweeps for regular and extensive tests. For feasible domains it can enumerate every bit pattern; otherwise it samples values spaced by representational distance for floats and by linear spacing for integers.

## Important APIs/Data Structures

`SpacedInput<Op>` abstracts tuple-shaped input generation. `logspace_steps` converts operation domain ranges into float iterators using `logspace`. `EitherIter` hides whether the implementation selected exhaustive or sampled iteration. `total_value_count`, `total_value_count_int`, and `exhaustive_float` decide if complete coverage fits. `get_test_cases<Op>` is the public entry point.

## Control Flow

Each tuple implementation asks `iteration_count` for per-argument budgets. If all argument domains fit inside those budgets, it enumerates all float bit patterns or integer ranges and combines them with Cartesian products. Otherwise it calls `logspace_steps` for floats and `linear_ints` for integers. Mixed signatures combine the appropriate strategy per argument.

## Dependencies

The file depends on `CheckCtx`, `MathOp`, `Arg0`/`Arg1`/`Arg2`, `run_cfg::iteration_count`, `run_cfg::int_range`, `num::{logspace, linear_ints, full_range}`, `domain::get_domain`, and `generate::{product2, product3}`. It also relies on `libm::support::{Float, Int, MinInt}` for bit-level range enumeration.

## Integration Points

This is the main generator for quick-space comparison tests and the extensive MPFR runner. It integrates tightly with `run_cfg.rs`, because environment variables and slow-platform logic determine whether f16/f32 tests become exhaustive or sampled.

## Risks

Count math is central: an incorrect expected count causes progress and `KnownSize` assertions to mislead. Some integer tuple implementations use the first argument's iteration count for both positions, so changes should be checked carefully against intended coverage. Exhaustive paths can become enormous if feature gates expose wider types with high iteration overrides.

## Test/Build Signals

Signals include test logs from `iteration_count`, extensive runner progress totals, and failures when actual completed cases differ from expected totals. Build failures reveal missing tuple support for new operation signatures.

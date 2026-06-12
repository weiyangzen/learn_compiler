# Research: sources/llvm-project/third-party/benchmark/test/user_counters_thousands_test.cc

## Purpose
This file tests human-readable thousands-base customization for user counters in console output while preserving raw numeric JSON and CSV values.

## Important APIs/data structures
`BM_Counters_Thousands` populates `state.counters` with `benchmark::Counter` instances using default scaling, `Counter::OneK::kIs1000`, and `Counter::OneK::kIs1024`. The harness checks `Results` values with `CHECK_FLOAT_COUNTER_VALUE`.

## Control flow
The benchmark runs with two repetitions. Console expectations verify base-1000 `M` formatting and base-1024 `Ki`/`Mi` formatting for iteration rows and aggregate rows. JSON and CSV expectations verify the underlying counter values remain scientific numeric values, while stddev aggregates are zero. `CheckThousands` skips aggregate rows and validates original benchmark values.

## Dependencies
It depends on `benchmark/benchmark.h`, `output_test.h`, and the string-util human-readable number code indirectly exercised through reporter output.

## Integration points
This file links counter metadata (`OneK`) to console formatting and to aggregate reporter behavior. It overlaps with `string_util_gtest.cc` for suffix formatting but validates the end-to-end reporter path.

## Risks
Floating formatting around `976.56[23]Ki` is intentionally tolerant for minor rounding variance. Any change in default counter base, suffix choice, CSV precision, or aggregate counter handling can break the golden patterns.

## Test/build signals
Passing shows that base customization only affects human-readable display and not the stored numeric values. Failure usually indicates changed human-readable formatting or counter metadata propagation.

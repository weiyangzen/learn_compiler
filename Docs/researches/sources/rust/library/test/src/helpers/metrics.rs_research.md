# Research: sources/rust/library/test/src/helpers/metrics.rs

## Purpose
Stores named benchmark metrics for console state.

## Important APIs/data structures
`Metric` holds `value` and `noise`. `MetricMap` wraps `BTreeMap<String, Metric>`, with `new`, `insert_metric`, and `fmt_metrics`.

## Control flow
Bench results insert median and deviation values into the map. Formatting iterates in BTreeMap key order to produce deterministic output.

## Dependencies
Depends only on `std::collections::BTreeMap`.

## Integration points
`console::handle_test_result` populates `ConsoleTestState.metrics` for `TrBench` results.

## Risks
Fields are private, so external consumers must rely on formatting or insertion API. Noise sign semantics are documented but not enforced.

## Test/build signals
`src/tests.rs::test_metricmap_compare` covers equality/comparison behavior.

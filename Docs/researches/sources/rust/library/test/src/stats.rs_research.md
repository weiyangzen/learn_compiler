# Research: sources/rust/library/test/src/stats.rs

## Purpose
Provides descriptive statistics used by benchmark sampling.

## Important APIs/data structures
`Stats` trait defines sum, min, max, mean, median, variance, standard deviation, median absolute deviation, percentiles, quartiles, and interquartile range for `[f64]`. `Summary` stores a snapshot of all metrics. `winsorize` caps outliers by percentile.

## Control flow
`Summary::new` calls the trait methods. Percentiles and quartiles sort local copies and interpolate ranks. Sum uses partials for improved floating-point accuracy. Winsorization sorts a copy, computes low/high percentile caps, and mutates samples in place.

## Dependencies
Depends on `std::mem`; tests are included under `#[cfg(test)]`.

## Integration points
`bench.rs` uses `Summary::new` and `winsorize` for benchmark reports and convergence checks.

## Risks
Comments note NaN, infinity, and overflow limitations. Methods assert non-empty samples for most statistics.

## Test/build signals
`src/stats/tests.rs` provides broad distribution-based checks and benchmark helpers.

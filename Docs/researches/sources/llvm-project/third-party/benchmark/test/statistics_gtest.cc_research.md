# Research: sources/llvm-project/third-party/benchmark/test/statistics_gtest.cc

## Purpose
This file provides unit tests for the statistical helper functions used by Google Benchmark aggregate reporting.

## Important APIs/data structures
The tested APIs are `benchmark::StatisticsMean`, `benchmark::StatisticsMedian`, `benchmark::StatisticsStdDev`, and `benchmark::StatisticsCV` from `../src/statistics.h`. Test vectors are initializer lists of doubles.

## Control flow
Four GoogleTest cases call the statistics functions with fixed datasets and compare the results using `EXPECT_DOUBLE_EQ` or `ASSERT_NEAR` for the coefficient of variation case that needs tolerance.

## Dependencies
It depends on internal `../src/statistics.h` and GoogleTest. No benchmark executable runtime is needed.

## Integration points
These helpers feed aggregate rows such as mean, median, standard deviation, and CV in reporter tests. Correctness here directly supports output tests that validate aggregate names and values.

## Risks
The test uses small deterministic datasets and does not cover empty vectors, NaN, infinities, or numerically extreme inputs. Changes from sample to population standard deviation semantics would be caught by these exact expectations.

## Test/build signals
Passing means the core aggregate statistics maintain the expected formulas for representative values. Build failures indicate internal header/API movement; assertion failures indicate formula or precision changes.

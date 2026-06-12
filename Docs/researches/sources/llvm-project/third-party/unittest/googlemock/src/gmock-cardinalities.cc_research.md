# Research: sources/llvm-project/third-party/unittest/googlemock/src/gmock-cardinalities.cc

## Purpose
This file implements GoogleMock cardinalities: the call-count constraints used by `.Times(...)` in expectations.

## Important APIs/Data Structures
The internal `BetweenCardinalityImpl` implements `CardinalityInterface` for inclusive lower and upper call bounds. Public factory functions are `AtLeast(int)`, `AtMost(int)`, `AnyNumber()`, `Between(int, int)`, and `Exactly(int)`. `Cardinality::DescribeActualCallCountTo` formats observed call counts.

## Control Flow
`BetweenCardinalityImpl` normalizes invalid constructor inputs to nonnegative, ordered bounds while reporting nonfatal failures via `internal::Expect`. Satisfaction checks compare call counts against `[min_, max_]`; saturation checks compare against `max_`. Description formatting maps common cases such as zero, one, two, exact counts, at-most, at-least, and unbounded any-number counts to human-readable text.

## Dependencies
It includes `gmock/gmock-cardinalities.h`, `gmock/internal/gmock-internal-utils.h`, and `gtest/gtest.h`, plus standard limits and streams. It uses `INT_MAX` to represent the unbounded upper limit for `AtLeast` and `AnyNumber`.

## Integration Points
`gmock-spec-builders.h` uses these factories to infer cardinality from action clauses and to enforce `.Times(...)`. Runtime expectation diagnostics call `DescribeTo` and `DescribeActualCallCountTo`.

## Risks
Invalid bounds are repaired after reporting, so tests may continue with a sanitized cardinality. Overflow is avoided by using `int` and `INT_MAX`, but callers must still avoid nonsensical call-count values. Diagnostic wording changes can affect tests that assert exact failure messages.

## Test/Build Signals
Tests should cover all factory functions, invalid negative and inverted ranges, satisfaction/saturation predicates, and descriptions for zero, once, twice, exact, at-most, at-least, between, and any-number cases.

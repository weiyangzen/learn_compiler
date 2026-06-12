# Research: sources/llvm-project/offload/include/Utils/ExponentialBackoff.h

## Purpose
This header implements a small exponential backoff counter for heuristics that need damped threshold decisions.

## Important APIs and Data Structures
`utils::ExponentialBackoff` stores `Count`, `MaxCount`, `CountThreshold`, and `BackoffFactor`. It exposes `increment`, `decrement`, and `isAboveThreshold`.

## Control Flow
Construction validates non-negative max/threshold and a backoff factor in `[0, 1)`. `increment` increases count linearly up to `MaxCount`; `decrement` multiplies count by the factor; `isAboveThreshold` compares count against the threshold.

## Dependencies
It depends on assertions, math, and fixed-width integer support.

## Integration Points
Runtime heuristics can use this to react to repeated events while decaying the signal after quiet periods.

## Risks
`decrement` multiplies an integer by a double and assigns back to `int64_t`, so truncation is part of the behavior. A factor of zero resets immediately.

## Test and Build Signals
Unit tests should validate saturation, decay, threshold comparison, and constructor assertions for invalid parameters.

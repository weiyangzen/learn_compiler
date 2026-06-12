# Research: sources/rust/library/coretests/tests/simd.rs

## Purpose
This file provides a small smoke test for portable SIMD operations in coretests.

## Important APIs/Data Structures
It imports `core::simd::prelude::*` and uses `f32x4::from_array`, unary negation, multiplication by `f32x4::splat(0.5)`, and `abs`.

## Control Flow
The single test creates a four-lane vector of ones, negates it, halves it, takes absolute value of the negative vector, and asserts the resulting vectors equal expected values.

## Dependencies
It depends on portable SIMD types and operator impls being available in this test configuration.

## Integration Points
The test gives basic coverage that SIMD prelude types integrate with arithmetic operators and equality assertions.

## Risks
Coverage is intentionally shallow. It can catch missing type/operator wiring but not lane-specific backend bugs beyond the simple all-lanes-equal case.

## Test/Build Signals
Passing confirms basic `f32x4` construction, splat, negation, multiplication, absolute value, and equality work.

# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/fraction.hpp

## Purpose

This header provides continued-fraction evaluators for Boost.Math. It implements modified Lentz-style iteration for generators that yield either `(a, b)` pairs or simple denominator terms.

## Important APIs and Data Structures

- `continued_fraction_b(Gen& g, factor, max_terms)` and overloads using bit precision or unlimited iteration.
- `continued_fraction_a(Gen& g, factor, max_terms)` and overloads using bit precision or unlimited iteration.
- `detail::fraction_traits` extracts `a(v)` and `b(v)` from generator return values.
- `detail::tiny_value` supplies nonzero fallback values to avoid division by zero during recurrence.

## Control Flow

The implementation pulls an initial generator value, initializes Lentz recurrence variables `C`, `D`, and `f`, then repeatedly consumes generator terms. Each iteration updates `D`, `C`, computes a correction `delta = C * D`, multiplies it into `f`, and stops when `abs(delta - 1)` is below the requested factor or `max_terms` is exhausted. The `a` variant returns the continued fraction including the initial `a0 / f` form.

## Dependencies

The header depends on Boost.Math config, type traits, numeric limits, tuple support, precision helpers, complex helpers, and fixed-width integer typedefs.

## Integration Points

Special functions in Boost.Math use these helpers to evaluate continued-fraction expansions with controllable convergence and iteration counts. The generator abstraction allows each function to encode its recurrence terms locally.

## Risks

Convergence depends on generator correctness and the chosen tolerance. `max_terms` is both input budget and output count, so callers must preserve that contract. Disabled exceptions and GPU builds rely on noexcept expressions matching arithmetic behavior.

## Test and Build Signals

Tests should use known continued fractions, convergence-limited cases, zero intermediate denominator handling, complex-capable values, and both factor- and bits-based overloads. Build signals include C++03-compatible Boost configurations and GPU-enabled annotations.

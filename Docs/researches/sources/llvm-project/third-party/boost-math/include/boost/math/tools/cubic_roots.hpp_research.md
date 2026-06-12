# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/cubic_roots.hpp

## Purpose
This header solves cubic equations with real coefficients, returning real roots only, and provides residual and condition-number helpers for cubic root quality analysis.

## Important APIs/Data Structures
`cubic_roots<Real>(a, b, c, d)` returns `std::array<Real, 3>` with unavailable roots filled as quiet NaN. `cubic_root_residual<Real>` returns `{residual, expected_residual}`. `cubic_root_condition_number<Real>` returns a relative root-condition estimate.

## Control Flow
`cubic_roots` handles degenerate cubic, quadratic, linear, constant, and zero-constant cases first. For true cubics it normalizes coefficients, computes Numerical Recipes `Q` and `R`, uses the trigonometric branch when three real roots are indicated, otherwise uses cube-root expressions and detects repeated real roots through `A == B` or zero discriminant-like argument. It then polishes each candidate root with one Halley/Newton-style step using fused multiply-add Horner evaluation and sorts the output.

## Dependencies
It includes `<algorithm>`, `<array>`, `boost/math/special_functions/sign.hpp`, and `boost/math/tools/roots.hpp` for `quadratic_roots`. It also relies on `<limits>` and math functions available through included headers.

## Integration Points
This is a focused algebraic solver that can be used by polynomial, geometry, and diagnostic routines that only need real cubic roots and quality metrics.

## Risks
Complex roots are represented as NaN slots, so callers must filter. Exact floating comparisons are used intentionally for repeated-root detection but remain sensitive. The polish loop touches NaN slots, relying on normal NaN propagation. Degenerate paths depend on `quadratic_roots` behavior.

## Test/Build Signals
Tests should cover triple roots, double roots, one-real-root cubics, three-real-root cubics, degenerate quadratic/linear/constant equations, zero constant term, sorted order, residual bounds, and condition infinities at zero or multiple roots.

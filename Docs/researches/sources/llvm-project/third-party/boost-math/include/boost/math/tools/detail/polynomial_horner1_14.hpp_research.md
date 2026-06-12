# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/polynomial_horner1_14.hpp

## Purpose
This machine-generated detail header supplies first-order Horner overloads for polynomial coefficient counts up to 14.

## Important APIs/Data Structures
The file defines the overload family `evaluate_polynomial_c_imp<T, V>` for `N = 0..14`. Coefficients use ascending powers; the largest overload starts with `a[13]`.

## Control Flow
The integral-constant tag selects the unrolled body at compile time. The selected body performs sequential Horner nesting and returns the final value cast to `V`.

## Dependencies
The header assumes prior inclusion of Boost.Math config and integral-constant support and declares only in the detail namespace.

## Integration Points
It participates in the first-order Horner method selected by Boost.Math's polynomial evaluation configuration.

## Risks
Incorrect method inclusion can conflict with other generated files sharing the order-based include guard. Numerical differences versus second-order or Estrin evaluation are possible.

## Test/Build Signals
Build signals include public polynomial API tests for thirteenth-degree coefficient tables and compile-time method-selection coverage.

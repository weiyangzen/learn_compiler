# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/polynomial_horner1_9.hpp

## Purpose
This file contributes first-order Horner polynomial evaluator overloads for coefficient counts up to 9.

## Important APIs/Data Structures
The key API is `detail::evaluate_polynomial_c_imp<T, V>` with `boost::math::integral_constant<int, N>*` tags for `N = 0..9`. Coefficients remain ascending in memory.

## Control Flow
The selected overload runs a fully unrolled Horner expression. The `N = 9` specialization begins with `a[8] * x + a[7]` and descends to `a[0]`.

## Dependencies
The file has no local includes and depends on the surrounding Boost.Math polynomial infrastructure.

## Integration Points
It is selected indirectly by `polynomial.hpp` for first-order Horner method configurations and fixed coefficient counts not exceeding 9.

## Risks
Incorrect order tags lead to invalid coefficient reads. Since all operations are expanded inline, compiler bugs or warning verbosity may be more visible than with looped evaluation.

## Test/Build Signals
Reference tests should evaluate eighth-degree polynomials, verify the lower-count overloads remain available, and compile with strict warnings.

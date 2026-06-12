# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/jacobi.hpp

## Purpose
This header implements Jacobi polynomials and their first, second, and kth derivatives through recurrence formulas.

## Important APIs/Data Structures
- `jacobi<Real>(unsigned n, Real alpha, Real beta, Real x)` evaluates `P_n^(alpha,beta)(x)`.
- `jacobi_derivative<Real>(unsigned n, Real alpha, Real beta, Real x, unsigned k)` computes kth derivatives.
- `jacobi_prime` and `jacobi_double_prime` are convenience wrappers.

## Control Flow
The polynomial function rejects integral `Real` at compile time. It returns `1` for `n == 0`, seeds the first polynomial from `alpha`, `beta`, and `x`, then iterates a three-term recurrence using computed `denom`, `gamma1`, and `gamma0` coefficients. The derivative function returns zero for `k > n`; otherwise it multiplies a scale product `(alpha + beta + n + j) / 2` for `j = 1..k` and evaluates a shifted lower-degree Jacobi polynomial.

## Dependencies
The header uses standard `<limits>` and `<stdexcept>`, although it does not currently throw at runtime. It does not use Boost policy machinery.

## Integration Points
The functions live directly in `boost::math` and can be used by polynomial and orthogonal-function code without pulling in heavier Boost.Math policy dependencies.

## Risks
There is no validation for mathematical parameter domains such as `alpha` or `beta` restrictions used by some orthogonality contexts. The recurrence can be unstable for high degree or near singular coefficient combinations. No checked narrowing or overflow policy is applied.

## Test/Build Signals
Tests should cover low-degree closed forms, derivative identities, `k > n`, symmetry relations where applicable, high-degree regression values, and compile-time rejection of integral `Real`.

# Research: sources/llvm-project/third-party/boost-math/include_private/boost/math/tools/solve.hpp

## Purpose
This private header provides a small linear-system solver for Boost.Math tooling: find vector `x` such that `A x = b`.

## Important APIs/data structures
The only public API is `template <class T> boost::numeric::ublas::vector<T> solve(const boost::numeric::ublas::matrix<T>& A_, const boost::numeric::ublas::vector<T>& b_)`. It uses uBLAS `matrix<T>`, `vector<T>`, and `permutation_matrix<>`.

## Control flow
The function copies inputs, factorizes the matrix with `lu_factorize`, solves with `lu_substitute`, then performs one iterative refinement step. The refinement computes the residual `prod(A_, b) - b_`, solves the LU system for the correction, subtracts it from the solution, and scans the relative correction magnitude.

## Dependencies
It includes Boost config/assert support and uBLAS LU, matrix, and vector headers. MSVC warning pragmas suppress conversion/deprecation warnings around uBLAS includes.

## Integration points
`remez.hpp` uses this function to solve approximation systems. Other Boost.Math private tools can use it wherever uBLAS matrices are already the data representation.

## Risks
The file explicitly warns that it uses undocumented and untested uBLAS code. It does not check the return value of `lu_factorize`, so singular or ill-conditioned matrices can silently produce bad solutions. The relative error scan divides by `b[i]`, so zero solution components can create infinities or NaNs in the diagnostic variable.

## Test/build signals
Compile signals come from uBLAS availability. Runtime validation should multiply `A_` by the returned vector and check residuals, especially for ill-conditioned matrices and the Remez systems that are known to approach singularity.

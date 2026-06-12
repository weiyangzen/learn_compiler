# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/jacobi_theta.hpp

## Purpose
This header implements real Jacobi theta functions theta1 through theta4, tau-parameterized variants, and `theta3 - 1` / `theta4 - 1` accuracy-preserving variants.

## Important APIs/Data Structures
- Public q-parameter APIs: `jacobi_theta1`, `jacobi_theta2`, `jacobi_theta3`, `jacobi_theta4`, `jacobi_theta3m1`, and `jacobi_theta4m1`.
- Public tau APIs: `jacobi_theta1tau`, `jacobi_theta2tau`, `jacobi_theta3tau`, `jacobi_theta4tau`, `jacobi_theta3m1tau`, and `jacobi_theta4m1tau`.
- Internal helpers: `_jacobi_theta_converged`, `_jacobi_theta_sum`, and `_IMAGINARY_jacobi_theta*tau` modular-transform implementations.

## Control Flow
The q APIs validate `0 < q < 1`, convert to `tau = -log(q) / pi`, and call tau implementations. Tau APIs validate `tau > 0`. For `tau < 1`, they reduce `z` modulo `pi` or `2*pi` and use imaginary/modular transformation helpers to improve convergence for large `q`. For `tau >= 1`, they sum the defining trigonometric series until the current exponential term is zero or smaller than epsilon times the previous term. The `m1` variants avoid loss of significance by summing only the nonconstant tail when that is numerically useful.

## Dependencies
The header depends on Boost complex support, precision and promotion tools, policy error handling, constants, and standard math through Boost macros.

## Integration Points
The API follows Boost.Math promotion, policy normalization, FPU exception guards, and checked narrowing. It provides both q and tau parameterizations, allowing callers to avoid repeated logarithm conversion when tau is already known.

## Risks
Convergence depends on epsilon and can be slow near difficult parameter boundaries. The modular transformations introduce periodic reduction and sign-sensitive branch behavior. Domain requirements are strict real-parameter constraints; complex theta functions are not implemented here despite inclusion of complex support.

## Test/Build Signals
Tests should cover invalid q/tau, zeros of theta1 at `z = 0`, small and large q via tau thresholds, `m1` accuracy for small q, periodicity in `z`, and consistency between q and tau APIs.

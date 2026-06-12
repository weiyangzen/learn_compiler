# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_cf.hpp

## Purpose
This header provides continued-fraction term generators and wrappers for several low-order generalized hypergeometric functions: `0F1`, `1F0`, `1F1`, `1F2`, and `2F1`.

## Important APIs/Data Structures
The primary template is `hypergeometric_pFq_cf_term<T,p,q>`, with specializations for `(0,1)`, `(1,0)`, `(1,1)`, `(1,2)`, and `(2,1)`. Each specialization returns continued-fraction coefficient pairs. `compute_cf_pFq` runs `tools::continued_fraction_b`. Public detail wrappers are `hypergeometric_0F1_cf`, `hypergeometric_1F0_cf`, `hypergeometric_1F1_cf`, `hypergeometric_1F2_cf`, and `hypergeometric_2F1_cf`.

## Control Flow
Each term generator starts with `(0,1)`, increments numerator and denominator parameters per term, computes a negative numerator proportional to the hypergeometric series ratio, and returns `(numer, 1 - numer)`. `compute_cf_pFq` applies policy epsilon and max-iteration checks. The wrappers transform the continued-fraction denominator into `1 + first_series_term / result`.

## Dependencies
The file has no explicit include lines in the active body but expects Boost.Math fraction tools, policies, and standard math to be available from the including context.

## Integration Points
These helpers are generic alternatives to direct series in the hypergeometric implementation. They share names with a specialized `1F1` continued fraction in `hypergeometric_1F1_cf.hpp`, so include order and overload signatures matter.

## Risks
Continued fractions can converge slowly or to numerically poor values outside suitable domains. The templates are only specialized for a fixed set of small `(p,q)` pairs; unsupported pairs fail at compile time. Denominator parameters at or near poles are not locally checked.

## Test/Build Signals
Tests should instantiate every specialization and compare against direct series in safe regions. Failure tests should cover policy iteration exhaustion and singular denominator parameters at the caller layer. Build tests should ensure no collision with the specialized `hypergeometric_1F1_cf` overload that takes a diagnostic function string.

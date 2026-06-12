# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_large_a.hpp

## Purpose
This header provides a DLMF 13.8.9 asymptotic approximation for `1F1` with large negative `a`, small `b`, and small `z`. The comments explicitly describe it as not very useful and only a few digits accurate even for large `a`.

## Important APIs/Data Structures
The single API is `hypergeometric_1F1_large_neg_a_asymtotic_dlmf_13_8_9<T, Policy>(a,b,z,pol)`. It computes a Bessel-J approximation multiplied by gamma, exponential, and power terms.

## Control Flow
The function evaluates `cyl_bessel_j(b - 1, sqrt(2*z*(b - 2*a)))`, multiplies by `tgamma(b) * exp(z/2)`, then forms `p = pow((b/2 - a) * z, (1-b)/4)` and multiplies by `p` twice. There is no internal convergence, domain, or scaling machinery.

## Dependencies
The file itself has no explicit include lines in its active body; it expects callers to include Bessel, gamma, and standard math dependencies before use.

## Integration Points
This is a low-level candidate approximation for the broader `1F1` dispatcher. Because it lacks guards and scaling, callers must restrict it to a safe domain and handle policy behavior through the called Boost.Math functions.

## Risks
The method is explicitly low-accuracy and domain-sensitive. It can take square roots or powers of invalid real values if called outside its intended region. The function name contains the misspelling `asymtotic`, which is part of the API spelling within detail code.

## Test/Build Signals
Tests should be limited to the documented large-negative-`a`, small-`b,z` region and should set relaxed accuracy expectations. Build coverage should ensure the header is never used without the transitive Bessel and gamma declarations it assumes.

# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_large_abz.hpp

## Purpose
This header selects and implements strategies for `1F1(a,b,z)` when `a`, `b`, and `z` are all large and positive. It combines direct/shifted series, incomplete-gamma expansion, and Bessel approximations with recurrence-based parameter shifting.

## Important APIs/Data Structures
Important APIs include `is_negative_integer`, `hypergeometric_1F1_igamma`, `hypergeometric_1F1_shift_on_a`, `hypergeometric_1F1_shift_on_b`, `hypergeometric_1F1_large_igamma`, `hypergeometric_1F1_large_series`, `hypergeometric_1F1_large_13_3_6_series`, and `hypergeometric_1F1_large_abz`. `hypergeometric_1F1_igamma_series` caches 64 regularized gamma values for the incomplete-gamma expansion.

## Control Flow
The top-level `hypergeometric_1F1_large_abz` estimates costs for four methods: direct series, shifted series, gamma expansion, and Bessel expansion. Shift helpers move `a` and/or `b` into more stable regions, using recurrence ratios when straightforward recurrence would be unstable. The incomplete-gamma path shifts toward `a < b < z` before evaluating a cached gamma series. The shifted-series path reduces `a` and optionally shifts `b`, evaluates the generic series, then shifts back.

## Dependencies
It includes `hypergeometric_1F1_bessel.hpp`, `hypergeometric_series.hpp`, `boost/math/special_functions/gamma.hpp`, and `boost/math/special_functions/trunc.hpp`. It relies on recurrence coefficient types and recurrence tools supplied by surrounding includes.

## Integration Points
This is a dispatcher branch for the main `1F1` implementation. It calls the generic series, Bessel expansions, incomplete gamma functions, and recurrence utilities while maintaining caller-visible `log_scaling`.

## Risks
Cost estimates are heuristic and can choose a less accurate method near boundaries. Recurrence direction stability depends on inequalities such as `2a-b+z > 0`; some are asserted but not always fully guarded. Negative integer differences like `b-a` are special because recurrence and ratios may hit zero coefficients.

## Test/Build Signals
Tests should cover each selected method by constructing inputs that force direct series, shifted series, gamma, and Bessel paths. Boundary tests around `b == a`, `b-a == 0.5`, `b-a` negative integers, and large `z` near log-overflow limits are important. Scaling round trips should be checked with high-precision references.

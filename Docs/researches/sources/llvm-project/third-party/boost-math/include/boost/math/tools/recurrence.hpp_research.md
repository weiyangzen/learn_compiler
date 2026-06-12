# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/recurrence.hpp

## Purpose
This header implements helpers for three-term recurrence relations of the form `a(n)w(n-1) + b(n)w(n) + c(n)w(n+1) = 0`. It provides ratio computation through continued fractions, forward/backward recurrence application, and iterator-like recurrence walkers.

## Important APIs/data structures
- `function_ratio_from_backwards_recurrence` returns `f_n / f_{n-1}` using `continued_fraction_a`.
- `function_ratio_from_forwards_recurrence` returns `f_n / f_{n+1}` by reversing coefficients.
- `apply_recurrence_relation_forward` and `apply_recurrence_relation_backward` iterate the recurrence for a fixed number of steps and optionally track logarithmic rescaling.
- `forward_recurrence_iterator` and `backward_recurrence_iterator` maintain adjacent recurrence values and advance with `operator++`.
- Detail helpers include `function_ratio_from_backwards_recurrence_fraction`, `recurrence_reverser`, and `recurrence_offsetter`.

## Control flow
Ratio helpers adapt a coefficient functor into continued-fraction terms and let `continued_fraction_a` perform convergence. Forward recurrence loops from `k = 0` upward, derives `third = -(a/c)first - (b/c)second`, rescales when values approach min/max limits, then rotates state. Backward recurrence evaluates coefficients at negative indices, computes the previous value, and similarly rescales. The iterators either accept two adjacent initial values or infer the missing value by solving a ratio continued fraction, then advance one recurrence step per increment.

## Dependencies
The file depends on standard type traits, tuple, utility, Boost.Math config, precision, tuple aliases, fraction/continued-fraction support, C++03 warning configuration, assertions, fp classification, and policy error handling.

## Integration points
Special functions that satisfy a three-term recurrence can supply a coefficient functor returning `(a,b,c)` tuples. The iterator forms integrate with algorithms that need streaming recurrence values. Policy hooks appear when inferred iterator starts check maximum series iterations.

## Risks
Correctness depends on choosing the stable recurrence direction; using the forward routine for a backward-stable relation can amplify error. Coefficient functors must avoid zero denominators in the formulas. Optional log rescaling protects overflow/underflow but changes how callers must interpret returned values. Continued-fraction pseudo-convergence in the forward ratio helper is explicitly approximate and can fail if behavior switches before convergence.

## Test/build signals
Tests should compare recurrence values against closed forms for representative stable forward and backward relations, exercise rescaling near numeric limits, verify `previous` output, and check policy iteration handling when continued fractions exhaust `max_iter`.

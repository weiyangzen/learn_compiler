# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_16.hpp

## Purpose
Provides generated method-2 rational Horner evaluation through coefficient count 16.

## Important APIs/Data Structures
The header contributes `evaluate_rational_c_imp` overloads selected by compile-time integer tags. It uses raw coefficient arrays and local scalar temporaries; no classes or public data types are introduced.

## Control Flow
The generated code handles counts 0 and 1 directly, counts 2 to 4 with direct Horner, and counts 5 to 16 with second-order Horner. In-range inputs use `x2`; out-of-range inputs use reciprocal `z` and `z2`. Numerator and denominator follow matching even/odd accumulation patterns.

## Dependencies
Depends on Boost.Math configuration and integral constant support. The header assumes it is included from a context that already defines the relevant macros.

## Integration Points
This file belongs to the method-2 generated detail sequence and services fixed arities through tag-selected overloads.

## Risks
There is no denominator-zero check or pointer validation. The branch condition may interact poorly with NaN-like custom numeric types. Manual edits are risky because the file is generated.

## Test/Build Signals
Build should instantiate the boundary arity 16. Numeric tests should compare against a reference evaluator for values inside and outside `[-1, 1]`.

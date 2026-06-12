# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner2_10.hpp

## Purpose
Generated second-order Horner rational evaluator supporting arities through 10. It separates even and odd powers for larger counts to reduce dependency depth compared with first-order nesting.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads in `boost::math::tools::detail` for integral tags 0 through 10. For arities 5 and above, it uses local scalar temporaries such as `x2` or `z2`; this variant commonly uses a small `V t[4]` temporary array to hold numerator-even, numerator-odd, denominator-even, and denominator-odd accumulators.

## Control Flow
Counts 0 through 4 use straightforward direct Horner forms. Counts 5 through 10 branch on `[-1, 1]`; the direct path evaluates even and odd coefficient streams in powers of `x2`, combines as `even + odd * x`, and divides. The reciprocal path mirrors that work with `z = 1 / x` and `z2 = 1 / (x * x)`.

## Dependencies
Relies on Boost.Math macro annotations and `boost::math::integral_constant`. No includes or public classes are declared here.

## Integration Points
This file integrates with the method-2 generated rational Horner family and exposes overloads selected by fixed coefficient count.

## Risks
The even/odd split is index-sensitive. Temporary array use requires `V` to be default-constructible enough for local array creation. Denominator zeros remain unchecked.

## Test/Build Signals
Compile should instantiate arities 4, 5, and 10 to cover transition behavior. Numeric tests should compare with a simple loop rational evaluator for both signs and magnitudes of `x`.

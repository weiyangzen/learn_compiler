# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/detail/rational_horner1_2.hpp

## Purpose
Smallest generated first-order rational Horner header in this group. It supports fixed-size rational evaluation for coefficient counts up to 2.

## Important APIs/Data Structures
Defines `evaluate_rational_c_imp` overloads for integral tags 0, 1, and 2. Inputs are raw coefficient pointers for numerator `a` and denominator `b`, plus evaluation value `x`. The arity tag selects the overload at compile time.

## Control Flow
Count 0 returns zero. Count 1 returns the constant ratio. Count 2 checks whether `x` is in `[-1, 1]`; the direct path computes `(a[1] * x + a[0]) / (b[1] * x + b[0])`, while the reciprocal path computes the equivalent reversed form using `z = 1 / x`.

## Dependencies
Depends on Boost.Math macro definitions and `boost::math::integral_constant` from the including context. There are no local includes, classes, or allocation.

## Integration Points
This file is the method-1 generated detail member for the two-coefficient boundary and supplies the tag-dispatched overloads for small rational arrays.

## Risks
No denominator-zero checking is performed. The branch comparison requires `V` to be orderable with integer literals. Since this is a generated header, manual modification risks inconsistency with the rest of the generated family.

## Test/Build Signals
Compile a translation unit that includes this generated header after the required Boost.Math configuration context Runtime tests should verify constant and linear rational functions at `x = 0`, `x = 1`, and a value with `|x| > 1`.

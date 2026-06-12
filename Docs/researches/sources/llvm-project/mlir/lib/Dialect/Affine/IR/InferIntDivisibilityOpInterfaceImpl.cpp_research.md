# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/InferIntDivisibilityOpInterfaceImpl.cpp

## Purpose
`InferIntDivisibilityOpInterfaceImpl.cpp` implements direct `InferIntDivisibilityOpInterface` behavior for selected affine operations. It infers unsigned and signed constant divisibility facts for affine expressions, affine apply results, affine min/max results, and affine delinearized indices.

## Important APIs/data structures
- `getDivisibilityOfOperand` converts incoming lattice values or constant integer operands into `ConstantIntDivisibility`.
- `AffineExprDivisibilityFinder` is an `AffineExprVisitor` that computes divisibility for constants, dims, symbols, add, multiply, floor/ceil division, and modulo expressions.
- `getResultDivisibilities` seeds dim/symbol divisibility facts and evaluates every result expression of an `AffineMap`.
- `inferAffineMinOrMaxResultDivisibility` unions divisibility facts across all possible min/max map results.
- Interface methods implemented: `AffineApplyOp::inferResultDivisibility`, `AffineMinOp::inferResultDivisibility`, `AffineMaxOp::inferResultDivisibility`, and `AffineDelinearizeIndexOp::inferResultDivisibility`.

## Control Flow
For affine maps, caller-provided operand divisibility facts are converted into constants when possible and default to minimum divisibility otherwise. The visitor recursively computes each expression's divisibility: constants are divisible by their absolute value, additions use GCD-like union, multiplication multiplies divisibilities, division divides only when the known divisibility is a multiple of the constant divisor, and modulo uses GCD with the constant modulus, treating a guaranteed zero result as divisibility top.

`affine.apply` assigns each map result's inferred divisibility to the corresponding op result. `affine.min` and `affine.max` compute each candidate expression then union all candidates because either candidate may be selected. `affine.delinearize_index` reconstructs each multi-index result as an affine expression in the linear index and dynamic basis symbols, then reuses the affine-map inference path per result.

## Dependencies
- `AffineOps.h` for affine op classes and basis accessors.
- `AffineExprVisitor` for recursive expression traversal.
- `InferIntDivisibilityOpInterface.h` for `IntegerDivisibility`, `ConstantIntDivisibility`, and `SetIntDivisibilityFn`.
- MLIR matchers for detecting constant integer operands.
- Standard numeric helpers such as `std::gcd` and `std::abs`.

## Integration Points
- The methods are attached to affine op classes declared by TableGen and compiled into `MLIRAffineDialect`.
- Integer divisibility analyses can query affine apply/min/max/delinearize results without understanding affine expression syntax themselves.
- The delinearize implementation depends on the same basis semantics exposed by `AffineDelinearizeIndexOp::getStaticBasis`, `getDynamicBasis`, `hasOuterBound`, and result ordering.

## Risks
- The implementation is conservative for non-constant divisors and dynamic modulo bases; it falls back to minimum divisibility where inference is not sound.
- Multiplication multiplies divisibility values directly, so very large divisibility facts could overflow the fixed unsigned representation if upstream lattice values are extreme.
- Constant matching uses zero/sign extension; callers must ensure constant integer attributes fit expectations for divisibility facts.
- `AffineDelinearizeIndexOp` assumes `argDivs` aligns with operands as `[linear_index, dynamic_basis...]`; interface callers must preserve operand order.
- Division by zero and invalid affine expressions deliberately collapse to minimum information rather than proving facts.

## Test/build signals
- Build coverage requires linking `MLIRInferIntDivisibilityOpInterface` into `MLIRAffineDialect`.
- Analysis tests should cover affine.apply expressions with add, mul, floordiv, ceildiv, mod, constants, and mixed dim/symbol facts.
- Min/max tests should confirm the result divisibility is the union across all map results.
- Delinearize tests should cover static basis, dynamic basis fallback, outer-bound presence, last-result modulo behavior, and constant linear-index divisibility.
- Negative tests should include non-constant divisors, zero divisors, and unknown operand facts to verify conservative minimum results.

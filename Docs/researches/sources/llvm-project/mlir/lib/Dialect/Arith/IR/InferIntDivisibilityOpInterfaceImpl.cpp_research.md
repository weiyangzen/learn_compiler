# Research: sources/llvm-project/mlir/lib/Dialect/Arith/IR/InferIntDivisibilityOpInterfaceImpl.cpp

## Purpose

This file provides direct `InferIntDivisibilityOpInterface` implementations for selected Arith operations. It lets integer divisibility analysis infer guaranteed unsigned and signed divisibility of operation results from operand divisibility facts and constant operands.

## Important APIs/data structures

The implemented methods are `inferResultDivisibility` on `ConstantOp`, `AddIOp`, `SubIOp`, `MinUIOp`, `MaxUIOp`, `MinSIOp`, `MaxSIOp`, `MulIOp`, `DivUIOp`, and `SelectOp`.

Key data structures are `IntegerDivisibility`, `ConstantIntDivisibility`, and `SetIntDivisibilityFn` from `InferIntDivisibilityOpInterface`. The helper `getDivisibilityOfOperand` extracts an already-known divisibility lattice value, falls back to constant integer matching, or returns divisibility by one when no fact is known.

## Control Flow

`getDivisibilityOfOperand` first checks whether the analysis provided an initialized divisibility. If not, it tries to match the SSA value as a constant integer and computes unsigned divisibility from zero-extension and signed divisibility from absolute sign-extension. If neither path succeeds, it returns `(1, 1)`.

For constants, the result divisibility is the absolute value-derived signed divisibility and zero-extension-derived unsigned divisibility of the integer attribute. For add, sub, min, and max operations, the result divisibility is the union/GCD of both operand divisibilities, because the result is only guaranteed divisible by divisors common to both possibilities or operands. For multiplication, the result divisibility multiplies the known divisibilities of both operands. For unsigned division by a constant RHS, the inferred result divisibility divides the LHS divisibility by the constant only when evenly divisible; otherwise it falls back to one. For select, the result is the union/GCD of the true and false arm divisibilities.

## Dependencies

The implementation depends on Arith IR declarations, MLIR matchers, `InferIntDivisibilityOpInterface`, APInt integer values, and C library absolute-value support. It does not define registration code itself; these methods are attached to generated op classes through the interface declarations in the dialect definitions.

## Integration Points

The file is compiled into `MLIRArithDialect`, making the interface methods available whenever the Arith dialect library is linked. It integrates with analyses and transformations that query integer divisibility to prove divisibility facts for simplification, bounds reasoning, or lowering.

## Risks

The implementation assumes constant integer values fit through `getZExtValue` and `getSExtValue`, so very wide constants may be problematic if used here without guarding elsewhere. `std::abs` on the most negative signed value can be a risk in plain C++ integer arithmetic after sign extension. `DivUIOp` only handles constant divisors and does not guard against a zero constant divisor in the visible code path; callers should not rely on this method for invalid IR. Multiplication of divisibility factors can overflow `uint64_t` if very large facts are propagated.

## Test/build signals

Build coverage comes from compiling `MLIRArithDialect` with the integer divisibility interface library linked. Test signals should include divisibility inference for constants, add/sub GCD behavior, min/max union behavior, multiplication factor products, select arm union, division by constants that do and do not evenly divide known divisibility, and unknown operands falling back to divisibility one.

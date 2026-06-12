# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferIntDivisibilityOpInterface.h

## Purpose
This header defines the C++ lattice data structures used by integer divisibility analysis and includes the generated operation interface declarations. It lets operations and dataflow analyses communicate known divisors for scalar integer values.

## Important APIs/Data Structures
`ConstantIntDivisibility` stores unsigned and signed divisors, exposes `udiv`, `sdiv`, equality, `getUnion` via `std::gcd`, and stream printing. `IntegerDivisibility` wraps an optional constant divisibility value, supports uninitialized state, `getMinDivisibility`, equality, `join`, and printing. `SetIntDivisibilityFn` is the callback type used by interface implementations.

## Control Flow
Dataflow calls generated `InferIntDivisibilityOpInterface` methods with argument lattice values. Implementations set result divisibility through the callback. Joins combine control-flow facts by taking gcds, preserving only divisibility guaranteed across paths.

## Dependencies
The header includes `mlir/IR/OpDefinition.h`, `<numeric>` for `std::gcd`, and `<optional>`. It includes `InferIntDivisibilityOpInterface.h.inc` after defining the lattice support types.

## Integration Points
Integer analysis passes and canonicalizations can use the generated interface to refine divisibility facts for operation results. The lattice integrates with MLIR dataflow through optional/uninitialized state and join semantics.

## Risks
The minimum analyzable divisibility is `(1, 1)`, so losing precision silently degrades to no useful divisibility. Implementations must set all relevant integer result values; missing callback calls leave facts uninitialized or stale depending on the analysis driver.

## Test/Build Signals
Tests should verify gcd join behavior, signed/unsigned divisor propagation, uninitialized joins, callback coverage for multi-result ops, and conservative behavior for unknown operations. Build success depends on generated interface inclusion.

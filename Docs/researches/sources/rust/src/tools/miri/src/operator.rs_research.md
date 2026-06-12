# Research: sources/rust/src/tools/miri/src/operator.rs

## Purpose

`operator.rs` customizes pointer binary operations and floating-point non-determinism helpers for Miri. It defines how pointer comparisons, pointer arithmetic used by atomics, NaN generation, and equal-argument floating min/max behavior are evaluated under Miri's provenance and nondeterminism model.

## Important APIs/Data Structures

- `EvalContextExt::binary_ptr_op` implements pointer comparison and limited pointer arithmetic.
- `EvalContextExt::generate_nan` produces deterministic or non-deterministic NaN results.
- `EvalContextExt::equal_float_min_max` chooses between equal float operands when nondeterminism is enabled.
- It uses `Pointer`, `Scalar`, `ImmTy`, `Immediate`, `Provenance`, and machine fields `float_nondet` and `rng`.

## Control Flow

`binary_ptr_op` matches the MIR binary operator. Equality and ordering comparisons convert scalar or scalar-pair immediates to raw bits and compare tuples lexicographically, ignoring provenance. Atomic-supported arithmetic/bitwise operations require a raw pointer left operand and `usize` right operand, convert the pointer address to a `usize` immediate, perform the normal integer binary op, and reconstruct a pointer with the original left-hand provenance and the new address. Other pointer operators are rejected with a span bug.

`generate_nan` returns the canonical NaN when float nondeterminism is disabled. Otherwise it builds candidate NaNs from a preferred quiet NaN, quieted NaN inputs, and signaling-preserving variants where possible, randomly picks one, and may flip the sign. `equal_float_min_max` returns the first operand unless nondeterminism is enabled, then randomly chooses either operand.

## Dependencies

The file depends on rustc MIR `BinOp`, rustc apfloat traits, Miri's RNG, interpreter scalar/immediate conversion helpers, and the general `binary_op` engine for integer operations. It is called from the `Machine` trait implementation in `machine.rs`.

## Integration Points

`machine.rs` delegates `Machine::binary_ptr_op`, `Machine::generate_nan`, and `Machine::equal_float_min_max` to this extension trait. Atomic RMW operations on raw pointers rely on pointer arithmetic behavior here. `math.rs` and math intrinsics indirectly rely on `generate_nan` through NaN adjustment and fixed-value edge cases.

## Risks

Pointer comparisons compare raw bits and scalar pairs lexicographically, so provenance does not affect ordering. Pointer arithmetic preserves only the left operand provenance, which matches the intended atomic pointer arithmetic model but should not be generalized accidentally. NaN candidate generation is a model of permitted nondeterminism, not a precise target-specific implementation. The helper panics on uninitialized immediates because those should have been rejected before operator evaluation.

## Test/Build Signals

Tests should cover pointer equality/order comparisons for thin and fat pointers, atomic pointer add/sub/bitwise operations preserving provenance, deterministic and nondeterministic NaN modes, signaling NaN handling, and equal min/max branch behavior under seeded RNG.

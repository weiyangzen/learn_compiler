# Research: sources/llvm-project/mlir/include/mlir/Transforms/EndomorphismSimplification.h

## Purpose

`EndomorphismSimplification.h` declares a reusable rewrite pattern template for pushing an endomorphism outside an algebraic operation: `g(f(x1), ..., f(xn))` becomes `f(g(x1, ..., xn))`.

## Important APIs and Data Structures

- `detail::CreateAlgebraicOpForEndomorphismSimplification` clones the source algebraic op with remapped operands.
- `EndomorphismSimplification` derives from `HomomorphismSimplification` with source and target algebraic operations being the same kind.
- Template functors identify the endomorphism operand/result, algebraic operands/result, compatible endomorphism ops, and algebraic ops.

## Control Flow

The pattern matches an algebraic operation whose relevant operands are all results of compatible endomorphism operations. It remaps those operands back to the endomorphism inputs, clones the algebraic op, clones one endomorphism around the new algebraic result, and replaces uses of the old algebraic result.

## Dependencies

The header depends on `HomomorphismSimplification.h`, which supplies the generic pattern implementation and MLIR rewrite infrastructure dependencies.

## Integration Points

Dialect canonicalization or optimization passes instantiate this template with dialect-specific functors for operations such as maps, casts, or algebraic combiners.

## Risks

Correctness entirely depends on caller-provided functors proving a true endomorphism and selecting the right operands/results. Cloning preserves other operation state, which may be invalid if attributes or side effects depend on original operands.

## Test and Build Signals

Signals include dialect-specific pattern tests for successful rewrites, negative tests for incompatible endomorphisms, multi-operand algebraic ops, verifier-clean cloned operations, and no rewrites for side-effecting or non-algebraic ops.

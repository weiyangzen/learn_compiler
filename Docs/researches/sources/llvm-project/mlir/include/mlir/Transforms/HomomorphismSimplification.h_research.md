# Research: sources/llvm-project/mlir/include/mlir/Transforms/HomomorphismSimplification.h

## Purpose

`HomomorphismSimplification.h` declares a generic rewrite pattern template for transforming `s(h(x1), ..., h(xn))` into `h(t(x1, ..., xn))` when `h` is a homomorphism from source algebraic operation `s` to target algebraic operation `t`.

## Important APIs and Data Structures

- `HomomorphismSimplification` derives from `RewritePattern`.
- Template functors identify homomorphism operand/result, source algebraic operands/result, target algebraic result, homomorphism compatibility, source algebraic ops, and target operation creation.
- Internal `matchOp` validates that all relevant source operands are results of compatible homomorphism ops.
- Internal `rewriteOp` remaps operands, creates target algebraic op, clones a homomorphism op, and replaces the source algebraic result.

## Control Flow

During greedy/canonicalization matching, the pattern first verifies the root is a source algebraic op with relevant operands. It checks every relevant operand is produced by a compatible homomorphism. On rewrite, it builds an `IRMapping` from homomorphism results to original inputs, creates the target algebraic operation, then clones one homomorphism around the target result.

## Dependencies

The header depends on MLIR `IRMapping`, pattern matching, values, support aliases, LLVM small vectors/casting, optional values, type traits, and utility headers.

## Integration Points

Dialect-specific simplification passes instantiate this pattern with local semantics. `EndomorphismSimplification.h` specializes it for the case where source and target algebraic operations are the same.

## Risks

The template cannot prove algebraic laws; caller functors must be correct. Replacement only targets the selected source algebraic result, so multi-result operations need careful functor choices. Cloning a homomorphism may duplicate side effects unless the matched operation is known safe.

## Test and Build Signals

Signals include instantiation build tests, dialect-specific rewrite tests, negative tests for incompatible homomorphisms or missing defining ops, multi-operand cases, and verifier-clean output after cloned operations and replacements.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexOps.td

## Purpose

`IndexOps.td` defines the Index dialect operation set for scalar `index` values. It covers arithmetic, division, remainder, min/max, shifts, bitwise logic, casts to and from fixed-width integers, comparison, sizeof, and constants.

## Important APIs and Data Structures

- `IndexOp` is the base class and declares `InferIntRangeInterface`.
- `IndexBinaryOp` standardizes two-index-input, one-index-output ops with a common assembly format and folder hook.
- Arithmetic and bitwise ops include `add`, `sub`, `mul`, `and`, `or`, `xor`, shifts, signed/unsigned min/max, divisions, and remainders.
- `Index_CastSOp` and `Index_CastUOp` implement `CastOpInterface`.
- `Index_CmpOp` uses `IndexCmpPredicateAttr` and returns `i1`.
- `Index_SizeOfOp`, `Index_ConstantOp`, and `Index_BoolConstantOp` materialize target index width and constants.

## Control Flow

ODS generates op classes with common parsing/printing, folders, and declared canonicalization hooks. Binary operations fold using target-independent APInt semantics. Cast operations convert between `index` and integer types with signed or unsigned extension when widening. `index.cmp` evaluates predicates and may fold to `index.bool.constant`.

## Dependencies

The file includes the Index dialect and enums plus cast, integer-range, type-inference, side-effect, asm, and op base TableGen definitions. It depends on C++ implementations for custom folders, canonicalizers, builders, and range inference.

## Integration Points

These operations are used by affine, SCF, memref/tensor dimension logic, and lowering pipelines that need target-independent pointer-width values. Conversions eventually lower them to concrete integer operations once target index width is known.

## Risks

Undefined behavior for division by zero, signed overflow division, and oversized shifts must remain consistent with documented semantics. Folding must preserve equivalence under 32-bit and 64-bit truncation. Signed and unsigned operations must not be interchanged despite `index` being signless.

## Test and Build Signals

Build signals include generated op declarations/definitions and successful C++ implementations for folders and canonicalizers. Test signals include parser/printer round trips, APInt folding across pointer widths, cast folding, compare predicates, range inference, and canonicalization of identity or absorbing arithmetic cases.

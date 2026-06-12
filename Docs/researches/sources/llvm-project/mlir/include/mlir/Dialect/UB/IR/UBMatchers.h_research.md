# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/UBMatchers.h

## Purpose
Provides matcher helpers for detecting UB dialect poison constants and poison attributes.

## Important APIs/data structures
`detail::poison_attr_matcher` matches any `Attribute` implementing `PoisonAttrInterface`, and can also match an `Operation *` by folding/binding a constant attribute. Public helper `ub::m_Poison()` returns this matcher for use with `matchPattern`.

## Control flow
For attributes, the matcher directly checks `isa<PoisonAttrInterface>`. For operations, it first uses `constant_op_binder<Attribute>` to extract a foldable constant attribute, then applies the attribute matcher.

## Dependencies
Depends on `UBOps.h` for poison interfaces/attrs and MLIR matcher infrastructure.

## Integration points
Used by rewrites, canonicalizations, and analyses that need to recognize poison values uniformly from values, operations, or attributes.

## Risks
Operation matching only succeeds for operations that expose a constant-foldable attribute. Non-constant operations producing poison-like semantics will not be matched unless they materialize a poison attr.

## Test/build signals
Tests should cover `matchPattern` on `ub.poison` values, `ub.poison` operations, direct `PoisonAttr`, and non-poison constants.

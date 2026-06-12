# Research: sources/llvm-project/mlir/include/mlir/IR/Matchers.h

## Purpose
`Matchers.h` provides lightweight LLVM-style pattern matchers for MLIR operations, values, and attributes. It supports matching constant-like operations, scalar and splat integer/float attributes, attribute presence and binding, operation names/classes, inferred integer ranges, and simple recursive operand patterns.

## Important APIs/Data Structures
- `attr_value_binder` binds the value inside a typed attribute.
- `constant_op_matcher` checks for the `ConstantLike` trait, while `constant_op_binder<AttrT>` folds a constant-like op and binds the folded attribute.
- `NameOpMatcher`, `AttrOpMatcher`, and `AttrOpBinder<AttrT>` match op names and attributes.
- `constant_float_value_binder`, `constant_float_predicate_matcher`, `constant_int_value_binder`, `constant_int_predicate_matcher`, and `constant_int_range_predicate_matcher` implement scalar/splat constant and integer-range predicates.
- `infer_int_range_op_binder` uses `InferIntRangeInterface` to bind inferred result ranges.
- `op_matcher<OpClass>` and `RecursivePatternMatcher<OpType, ...>` match concrete op classes and their operands.
- Public helpers include `m_Constant`, `m_Attr`, `m_Op`, `m_AnyZeroFloat`, `m_PosZeroFloat`, `m_NegZeroFloat`, `m_OneFloat`, `m_NaNFloat`, `m_PosInfFloat`, `m_NegInfFloat`, `m_Zero`, `m_NonZero`, `m_IntRangeWithoutZeroU`, `m_IntRangeWithoutZeroS`, `m_IntRangeWithoutNegOneS`, `m_One`, `m_ConstantFloat`, `m_ConstantInt`, and `matchPattern`.

## Control Flow
`matchPattern(Value, pattern)` looks through the defining operation and asks the matcher to match that operation. `matchPattern(Operation *, pattern)` directly invokes the matcher. Attribute matching first checks for null and then calls the attribute matcher. Constant operation binders require `ConstantLike`, call `fold` with no operands, assert that folding succeeds, and inspect the folded attribute. Recursive op matching checks op type and operand count, then enumerates operand matchers and either matches values directly or follows defining operations depending on matcher capabilities.

## Dependencies
The file includes builtin attributes, builtin types, op definitions, and `InferIntRangeInterface`. It uses MLIR `Attribute`, `Operation`, `Value`, `OpTrait::ConstantLike`, `OpFoldResult`, `SplatElementsAttr`, `FloatAttr`, `IntegerAttr`, shaped/vector/tensor/index types, `IntegerValueRange`, and `ConstantIntRanges`, plus LLVM detection utilities and APInt/APFloat behavior.

## Integration Points
These matchers are used by canonicalization patterns, rewrite patterns, simplification code, and tests that need concise structural predicates. The constant matchers integrate with operation folding and `ConstantLike`; range matchers integrate with `InferIntRangeInterface`; recursive matchers integrate with op class casting and operand-defining operation traversal.

## Risks
`constant_op_binder` asserts that all `ConstantLike` ops fold successfully, so malformed constant-like implementations can crash debug builds. Value matching only checks defining operations and returns false for block arguments. Splat matching is limited to `SplatElementsAttr`; non-splat dense constants are not matched by scalar binders. Recursive matching uses bitwise `&=` over all operand matchers, so later matchers still run after an earlier failure. Integer range predicates interpret ranges as signed or unsigned depending on the helper name.

## Test/Build Signals
Tests should cover constants as attributes and operations, splat vectors/tensors, operation name/class matching, attribute binding, null attributes, block arguments, recursive operand patterns, inferred integer range fallbacks, and signed/unsigned range helpers. Compile failures often indicate interface or type changes in folding, shaped types, or `InferIntRangeInterface`.

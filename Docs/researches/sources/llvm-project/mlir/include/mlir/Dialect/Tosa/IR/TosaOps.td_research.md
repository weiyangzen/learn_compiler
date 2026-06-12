# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaOps.td

## Purpose
Defines the main TableGen operation set for the MLIR TOSA dialect. It models the TOSA specification operations across tensor, convolution, pooling, activation, elementwise, reduction, data layout, scatter/gather, image, conversion, constant, custom, control-flow, and variable categories. The file also includes the utility and shape operation definition files at the end, making it the central operation aggregation point for generated TOSA op declarations/definitions.

## Important APIs/Data Structures
The important exported definitions are `def Tosa_*Op` operation records. Most operations derive from `Tosa_Op`, `Tosa_InferShapedTypeOp`, `Tosa_InferTensorTypeOp`, `Tosa_ElementwiseOp`, `Tosa_ElementwiseUnaryOp`, or `Tosa_ConvOp`, all provided by included TOSA base TableGen files. Operand/result constraints come from `TosaTypesBase.td`, such as `Tosa_Tensor4D`, `Tosa_Shape`, `Tosa_ScalarIntOrFloatTensor`, MXFP tensor constraints, and rank-specific index tensors. Attributes include TOSA array attributes, `Tosa_NanPropagationModeAttr`, `Tosa_RoundingModeAttr`, `Tosa_ResizeModeAttr`, `Tosa_BlockSizeAttr`, `TypeAttrOf<Tosa_AccType>`, symbols, and dense arrays.

## Control Flow
The file is declarative, so runtime flow is generated from operation definitions. Each op specifies operands, results, traits, availability profiles/extensions, builders, custom parsers/printers, folders, verifiers, canonicalizers, or interface methods. Generated C++ hooks call out to implementation files for verifier/folder/canonicalizer behavior. TOSA control flow is represented by `tosa.cond_if` and `tosa.while_loop`, each with single-block regions and implicit `YieldOp` terminators.

## Dependencies
It includes MLIR op base, side-effect, infer-type, loop-like, symbol, and TOSA interface/base/type files. It depends on `TosaTypesBase.td` for all tensor/type constraints and on `TosaOpBase.td`/`TosaInterfaces.td` for dialect-specific op classes, attributes, availability records, and interfaces. It includes `TosaUtilOps.td` and `TosaShapeOps.td`.

## Integration Points
Generated op classes are consumed by `mlir/Dialect/Tosa/IR/TosaOps.h` and downstream verifier, canonicalization, folder, conversion, and transform code. Profile/extension metadata integrates with TOSA validation and target environment checking. Quantization builders integrate with `QuantUtils.h` and implementation-side builder logic. Shape inference traits and interfaces integrate with TOSA shape propagation passes and lowering helpers.

## Risks
This file is a high-blast-radius dialect contract. Changing operand constraints, traits, availability, or assembly formats can break textual IR compatibility, verifier behavior, generated builders, pass pattern matching, and downstream conversions. Several ops intentionally use `NoMemoryEffect` instead of `Pure` due to undefined behavior risks, so trait changes can alter optimization legality. TOSA spec evolution is visible in 1.1 draft and MXFP/block-scaled operations and may require synchronized validation changes.

## Test/Build Signals
Build signals are TableGen generation of TOSA op declarations/definitions and any C++ compile failures in generated users. Runtime signals include MLIR parser/printer tests, verifier diagnostics, shape inference tests, canonicalization/folding tests, and TOSA validation tests using profile/extension combinations.

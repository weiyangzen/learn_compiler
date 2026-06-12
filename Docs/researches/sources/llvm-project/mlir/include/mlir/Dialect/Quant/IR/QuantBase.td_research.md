# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/QuantBase.td

## Purpose
Defines the Quant dialect, its documentation, shared type predicates, and reusable operation traits.

## Important APIs/Data Structures
Declares `Quant_Dialect` with default type printer/parser and namespace `::mlir::quant`. It documents `!quant.uniform` per-layer, per-axis, and sub-channel quantization. Predicates include `quant_QuantizedType`, scalar/tensor wrappers, integer-or-quantized types, and shape consistency traits such as `quant_SameScalarOrTensorShape` and `quant_IntegerAndQuantizedCombination`.

## Control Flow
The file is declarative. Semantic flow is captured as verifier constraints: cast-like ops must preserve scalar/tensor shape, use compatible expressed/storage types, and respect per-axis or sub-channel integrity rules.

## Dependencies
Depends on `mlir/IR/OpBase.td`. Its predicates refer to C++ `mlir::quant::QuantizedType` and standard MLIR tensor/integer/float type predicates.

## Integration Points
Included by `QuantOps.td`; its dialect description is used for generated docs and dialect registration. The shared predicates define verifier behavior for all Quant cast ops.

## Risks
The documented quantization rules are also invariants expected by verifiers. If docs, predicates, and C++ type verification diverge, invalid per-axis/sub-channel types may pass in some contexts and fail later in lowering.

## Test/Build Signals
TableGen generation of Quant ops and dialect docs validates syntax. IR tests should exercise valid and invalid quantized scalar/tensor combinations, per-axis channel dimensions, and sub-channel block/scale shape constraints.

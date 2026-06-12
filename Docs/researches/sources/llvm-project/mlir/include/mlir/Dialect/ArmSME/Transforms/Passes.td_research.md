# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/Transforms/Passes.td

## Purpose
This TableGen file defines ArmSME transform passes and pass-option enums for streaming SVE mode, ZA storage mode, tile allocation testing, outer product fusion, and vector legalization.

## Important APIs/Data Structures
Enums include `ArmStreamingMode` with disabled, streaming, locally streaming, and streaming-compatible modes, and `ArmZaMode` with disabled, new/in/out/inout ZA, and preserve ZA modes. Passes include `enable-arm-streaming`, `test-arm-sme-tile-allocation`, `arm-sme-outer-product-fusion`, and `arm-sme-vector-legalization`.

## Control Flow
TableGen emits pass base classes, enum conversion code, registration, command-line parsing, and docs. Pass options control function attributes for streaming/ZA, tile live-range dumping, preprocess-only behavior, and legalization/fusion behavior through implementation code.

## Dependencies
It includes `mlir/Pass/PassBase.td` and `mlir/IR/EnumAttr.td`. Dependent dialect declarations reference `func`, `arm_sme`, `vector`, `arith`, and `index` dialects depending on pass needs.

## Integration Points
The enable pass annotates `func.func` ops for Armv9 streaming/ZA modes. Tile allocation testing assigns tile IDs to `ArmSMETileOpInterface` ops. Outer product fusion targets chains of `arm_sme.outerproduct`. Vector legalization prepares vector IR for ArmSME lowering and may materialize Arith/Index ops.

## Risks
Streaming and ZA attributes are ABI- and architecture-sensitive; the file explicitly leaves legality checking to higher layers. Vector legalization is limited to exact multiples of SME tile sizes, so unsupported scalable shapes must fail cleanly. Fusion must preserve accumulator and signedness semantics.

## Test/Build Signals
Generated pass declarations, enums, C API, and docs should build. Lit tests should cover option parsing, generated function attributes, tile allocation diagnostics, outer product fusion examples, and vector legalization on legal and illegal scalable vector types.

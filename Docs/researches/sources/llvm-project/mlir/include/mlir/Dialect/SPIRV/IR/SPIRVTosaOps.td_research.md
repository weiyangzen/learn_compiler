# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVTosaOps.td

## Purpose

This large TableGen file defines SPIR-V extended instructions for the Arm graph/TOSA extension set. The operations model TOSA 1.0.1 style tensor computations under the SPIR-V `Tosa` extended instruction import and graph scope.

## Important APIs/Data Structures

- `SPIRV_TosaOp` is the base class for all TOSA extension ops. It derives from `SPIRV_ExtInstOp` with instruction set `Tosa`, version string `TOSA.001000.1`, an opcode, `InGraphScope`, SPIR-V 1.5 to 1.6 availability, extension `SPV_ARM_graph`, and capability `GraphARM`.
- Result helper bases expose C++ accessors for `TensorArmType` results and struct-of-two tensor results.
- Reusable op families include unary elementwise, float unary, binary, integer binary, boolean binary, convolution, comparison, and reduction classes.
- Neural-network and signal ops include `ArgMax`, `AvgPool2D`, `Conv2D`, `Conv3D`, `DepthwiseConv2D`, `FFT2D`, `MatMul`, `MaxPool2D`, `RFFT2D`, and `TransposeConv2D`.
- Elementwise ops include clamp/erf/sigmoid/tanh, arithmetic and logical binary ops, shifts, min/max/mul/pow/sub/table, unary abs/not/ceil/clz/cos/exp/floor/log/negate/reciprocal/rsqrt/sin, select, and comparisons.
- Reduction and shape/data movement ops include reduce all/any/max/min/product/sum, concat, pad, reshape, reverse, slice, tile, transpose, gather, scatter, resize, cast, and rescale.
- The file uses many declarative traits from `SPIRVTosaTypes.td` for type implications, rank/shape matching, broadcasting, quantization parameters, and attribute constraints.

## Control Flow

TOSA ops are graph-scope tensor operations with no MLIR regions in this file. Control flow is declarative and dataflow-oriented: each op consumes tensor operands and attributes, then produces tensor or struct results. Assembly formats encode attributes first for many ops, followed by tensor operands and result types.

## Dependencies

- Includes `SPIRVBase.td` for SPIR-V op infrastructure.
- Includes `SPIRVGraphOps.td` for graph-scope integration and Arm graph concepts.
- Includes `SPIRVTosaTypes.td` for Arm tensor constraints, TOSA enums, shape predicates, and attribute predicates.
- Includes `mlir/Interfaces/SideEffectInterfaces.td` for traits such as `Pure` and `NoMemoryEffect`.

## Integration Points

The file is included by `SPIRVOps.td`, so the TOSA extension ops become part of the generated SPIR-V dialect operation set. It integrates closely with Arm tensor types from `SPIRVTosaTypes.td`, graph scoping from `SPIRVGraphOps.td`, and parser helpers declared in `SPIRVTosaOps.h`. Conversion pipelines targeting SPIR-V graph execution can lower or import high-level TOSA operations into these extended instruction forms.

## Risks

- The file encodes a broad surface area of shape and type rules; missing or overly broad predicates can admit invalid TOSA graphs.
- Many ops set `hasVerifier = 1` selectively while the base class has `hasVerifier = 0`; coverage varies by operation.
- Quantized operations rely on zero-point tensor lengths, scale widths, rounding modes, and accumulator-type implications that must remain synchronized with the external TOSA spec.
- Custom assembly for 1D Arm tensor attributes must match parser/printer implementations.
- The extension is gated on SPIR-V 1.5+, `SPV_ARM_graph`, and `GraphARM`; forgetting availability checks can produce modules unsupported by target environments.

## Test/Build Signals

High-value tests include generated parser/printer coverage for every op family, verifier tests for convolution/pooling/matmul/reduction/broadcast shapes, quantization attribute tests for rescale and table-like ops, and availability tests for `SPV_ARM_graph`. Build failures usually indicate missing type predicates, custom parser declarations, enum attributes, or generated accessor mismatches.

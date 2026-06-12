# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSPIRVTosa/TosaToSPIRVTosaPass.cpp

## Purpose
This file defines the TOSA-to-SPIR-V Graph/TOSA pass, including default target environment construction, preflight validation, type conversions, and dialect conversion setup.

## Important APIs/data structures
Public helpers include `getDefaultVerCapExtAttr`, `constructTargetEnvAttrWithCapExtDefaults`, and `createTosaToSPIRVTosa`. The pass class is `TosaToSPIRVTosa`, derived from generated `impl::TosaToSPIRVTosaBase`. Type conversion helpers convert integer widths, tensor shapes to `spirv::TensorArmType`, and `tosa::shapeType` to rank-shaped tensor types.

## Control Flow
The pass looks up an existing SPIR-V target environment or constructs a default one with GraphARM and tensor capabilities/extensions. It verifies that required GraphARM capability and SPV_ARM graph/tensor extensions are present, rejects calls and nested funcs, builds a `SPIRVConversionTarget`, marks TOSA and func calls illegal, installs custom type conversions, populates graph conversion patterns, freezes the patterns, and applies partial conversion.

## Dependencies
The file depends on Func, SPIR-V IR, SPIR-V target/ABI support, SPIR-V conversion, TOSA IR, type utilities, dialect conversion, and the C++ algorithm header.

## Integration Points
This pass consumes the patterns from `TosaToSPIRVTosa.cpp`. It integrates with SPIR-V target environment lookup and produces SPIR-V ARM graph/tensor types for downstream SPIR-V serialization or validation.

## Risks
Shape conversion rejects ranked tensors with zero dimensions and erases partially dynamic detail by converting to fully dynamic ARM tensor shapes. Integer widths 4 and 48 are widened to 8 and 64. Calls must be inlined before the pass.

## Test/build signals
Tests should cover default target-env creation, rejection of missing capabilities/extensions, rejection of calls/nested funcs, scalar tensor shape conversion to `[1]`, partially dynamic shape conversion, zero-dimension failure, and integer width widening.

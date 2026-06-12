# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToSPIRVTosa/TosaToSPIRVTosa.h

## Purpose

This header declares pass and pattern APIs for lowering TOSA IR to SPIR-V Graph/TOSA representation.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_TOSATOSPIRVTOSA`. Public APIs include `tosa::createTosaToSPIRVTosa()`, `tosa::getDefaultVerCapExtAttr(MLIRContext *)`, `tosa::constructTargetEnvAttrWithCapExtDefaults(...)`, and `tosa::populateTosaToSPIRVTosaConversionPatterns(SPIRVTypeConverter &, RewritePatternSet &, spirv::TargetEnvAttr)`.

## Control Flow

Clients build a SPIR-V target environment, configure a SPIR-V type converter, populate TOSA-to-SPIR-V Graph/TOSA patterns, and run the pass or conversion. The pass wraps converted functions in SPIR-V module/graph constructs and rewrites TOSA tensor and shape types to SPIR-V ARM tensor types.

## Dependencies

The header includes SPIR-V conversion support and MLIR pass infrastructure. Semantic dependencies include TOSA, SPIR-V dialect, `SPIRVTypeConverter`, `spirv::TargetEnvAttr`, `spirv::ResourceLimitsAttr`, client API, vendor/device metadata, and MLIR context.

## Integration Points

This conversion is specialized for SPIR-V Graph/TOSA flows rather than the more common TOSA-to-Linalg path. It supplies target-environment construction helpers for callers that need defaults.

## Risks

Target environment defaults affect legality and capability use. Wrapping functions in SPIR-V module/graph structures changes symbol/module organization. Type conversion must match SPIR-V ARM tensor expectations.

## Test and Build Signals

Build signals include generated pass declaration and SPIR-V conversion type availability. Test signals include `tosa-to-spirv-tosa` producing `spirv.module`/`spirv.ARM.Graph` structure and valid target environment attributes.

# Research: sources/llvm-project/mlir/include/mlir/Conversion/UBToSPIRV/UBToSPIRV.h

## Purpose

`UBToSPIRV.h` declares the UB dialect to SPIR-V dialect conversion pass and pattern population API.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_UBTOSPIRVCONVERSIONPASS`. The public API is `ub::populateUBToSPIRVConversionPatterns(const SPIRVTypeConverter &, RewritePatternSet &)`.

## Control Flow

Clients configure SPIR-V type conversion, populate UB-to-SPIR-V patterns, and run dialect conversion. The pass converts supported UB operations to SPIR-V equivalents.

## Dependencies

Direct dependencies are `<memory>` and generated pass declarations. Semantic dependencies include UB dialect, SPIR-V dialect, `SPIRVTypeConverter`, and rewrite patterns.

## Integration Points

This conversion supports SPIR-V pipelines that need UB operations legalized before final target emission. It pairs with vector, tensor, SCF, and function SPIR-V conversions.

## Risks

SPIR-V may not model every UB semantic directly, so unsupported or approximate lowerings must be handled carefully. Type converter configuration must match the target SPIR-V environment.

## Test and Build Signals

Build signals include generated pass declaration compilation. Test signals include supported UB operations lowering to legal SPIR-V and unsupported cases failing cleanly.

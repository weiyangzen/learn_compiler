# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToLinalg/TosaToLinalg.h

## Purpose

`TosaToLinalg.h` declares passes, pipeline registration, and pattern APIs for lowering TOSA operations to Linalg tensor operations and Linalg named operations.

## Important APIs and Data Structures

Generated declarations are selected by `GEN_PASS_DECL_TOSATOLINALG` and `GEN_PASS_DECL_TOSATOLINALGNAMED`. Public APIs include `tosa::createTosaToLinalg()`, `tosa::createTosaToLinalgNamed(const TosaToLinalgNamedOptions &)`, `tosa::addTosaToLinalgPasses(...)`, `tosa::registerTosaToLinalgPipelines()`, `tosa::populateTosaToLinalgConversionPatterns(const TypeConverter &, RewritePatternSet *)`, and `tosa::populateTosaToLinalgNamedConversionPatterns(...)`.

## Control Flow

Pipeline builders add decomposition, optional validation/target annotation, general TOSA-to-Linalg conversion, and named-op conversion according to options. Pattern population receives a `TypeConverter` and fills a pattern set for dialect conversion.

## Dependencies

The header includes TOSA transform pass options and MLIR pass infrastructure. It semantically depends on TOSA, Linalg, tensor operations, type conversion, `OpPassManager`, `TosaToLinalgOptions`, `TosaToLinalgNamedOptions`, `TosaValidationOptions`, and `TosaAttachTargetOptions`.

## Integration Points

This is a major TOSA lowering entry point. It registers the TOSA-to-Linalg pipeline and exposes both direct pass factories and fine-grained pattern APIs for custom pipelines.

## Risks

Options such as disabling decompositions or preferring a convolution kernel layout can change both legality and performance. Validation and target attachment options affect whether the resulting IR matches target constraints. Named-op selection must preserve TOSA semantics exactly.

## Test and Build Signals

Build signals include generated pass declarations, access to TOSA option types, and pipeline registration. Test signals include general and named TOSA operations lowering to Linalg, pipeline registration by name, and option-specific convolution layout behavior.

# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToEmitC/SCFToEmitC.h

## Purpose

This header declares the SCF-to-EmitC conversion pass, pattern population API, and dialect conversion interface registration hook.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_SCFTOEMITC`. Public APIs are `populateSCFToEmitCConversionPatterns(RewritePatternSet &, TypeConverter &)` and `registerConvertSCFToEmitCInterface(DialectRegistry &)`. Important structures are `RewritePatternSet`, `TypeConverter`, and `DialectRegistry`.

## Control Flow

Clients provide a type converter and pattern set; the populate function appends patterns that preserve structured control flow while translating SCF operations to EmitC forms. Registry setup can install the conversion interface for generic convert-to-EmitC infrastructure.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h`, `<memory>`, and `Passes.h.inc`. It semantically depends on SCF, EmitC, dialect conversion, and the dialect registry.

## Integration Points

This conversion integrates with EmitC lowering pipelines where structured loops and conditionals are kept close to C-like constructs. The registry hook allows dialect-driven conversion discovery.

## Risks

Type conversion must match EmitC representability, and structured semantics must remain valid in generated C-like IR. Missing interface registration can cause generic conversion flows to skip SCF-to-EmitC patterns.

## Test and Build Signals

Build signals include compiling users of `TypeConverter` and generated pass declarations. Test signals include SCF loops/conditionals converted to EmitC dialect operations with no illegal SCF operations left in an EmitC pipeline.

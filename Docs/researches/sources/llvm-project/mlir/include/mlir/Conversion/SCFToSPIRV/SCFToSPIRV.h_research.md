# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToSPIRV/SCFToSPIRV.h

## Purpose

This header declares pattern-population support for lowering SCF control flow to SPIR-V structured control flow.

## Important APIs and Data Structures

The central data structure is `ScfToSPIRVContext`, an owning wrapper around `ScfToSPIRVContextImpl` with constructor, destructor, and `getImpl()`. The key API is `populateSCFToSPIRVPatterns(const SPIRVTypeConverter &, ScfToSPIRVContext &, RewritePatternSet &)`.

## Control Flow

Clients create a SPIR-V type converter, a context object, and a pattern set, then populate SCF-to-SPIR-V rewrite patterns. The context carries implementation state across pattern population/application, while patterns lower `scf.for`, `scf.if`, and loop terminators to SPIR-V CFG/structured constructs.

## Dependencies

The header directly uses `<memory>` and forward declarations for `Pass`, `SPIRVTypeConverter`, and `RewritePatternSet`. It semantically depends on SCF, SPIR-V dialect conversion, and type conversion.

## Integration Points

The patterns back the `convert-scf-to-spirv` pass declared in `SCFToSPIRVPass.h` and `Passes.td`. They feed SPIR-V module lowering where structured control flow cannot yield values directly and may require variables for carried results.

## Risks

SPIR-V structured control flow has stricter rules than SCF, especially for yielded values and region structure. Context lifetime must outlive pattern use. Incorrect type conversion can create invalid SPIR-V variables or block/control-flow forms.

## Test and Build Signals

Build signals include compilation of the context wrapper and pattern declarations. Test signals include SCF loops and conditionals converted to legal SPIR-V control flow with value yields represented through SPIR-V variables where needed.

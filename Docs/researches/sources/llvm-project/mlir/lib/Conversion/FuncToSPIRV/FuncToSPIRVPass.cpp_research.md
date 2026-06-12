# Research: sources/llvm-project/mlir/lib/Conversion/FuncToSPIRV/FuncToSPIRVPass.cpp

## Purpose
This file implements the pass that applies Func-to-SPIR-V conversion patterns to an operation, using a SPIR-V target environment and conversion options.

## Important APIs/data structures
The pass class is `ConvertFuncToSPIRVPass`, generated from `ConvertFuncToSPIRVPassBase`. It uses `spirv::lookupTargetEnvOrDefault`, `SPIRVConversionTarget`, `SPIRVConversionOptions`, `SPIRVTypeConverter`, `RewritePatternSet`, `populateFuncToSPIRVPatterns`, and `populateBuiltinFuncToSPIRVPatterns`.

## Control flow
`runOnOperation` first rejects a detached top-level `func.func` because dialect conversion needs the target operation to be nested in a block. It then looks up or creates the SPIR-V target environment, builds a conversion target and type converter using pass options for small scalar and unsupported float emulation, populates Func and builtin function conversion patterns, and runs `applyPartialConversion`.

## Dependencies
The pass depends on Func ops, the SPIR-V dialect, SPIR-V conversion infrastructure, generated conversion pass declarations, and dialect conversion.

## Integration points
This pass is the executable pass wrapper around the patterns in `FuncToSPIRV.cpp`. It is suitable for module-like or nested operations and relies on target environment attributes to decide legality and type conversion behavior.

## Risks
Running on a detached function with `--no-implicit-module` is explicitly unsupported. Incorrect or absent target environment attributes fall back to defaults, which may hide target-specific constraints. Pattern population is partial, so any remaining illegal Func or builtin operations cause pass failure.

## Test/build signals
Tests should include successful conversion in a module, the detached-function diagnostic, target environment option effects, and failure cases where unsupported Func operations remain illegal after partial conversion.

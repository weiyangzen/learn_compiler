# Research: sources/llvm-project/mlir/test/lib/Dialect/SPIRV/TestAvailability.cpp

## Purpose
Defines SPIR-V availability test passes: one prints operation availability metadata, and one converts test ops to SPIR-V ops under a target environment.

## Important APIs/Data Structures
- `PrintOpAvailability` queries min/max version, extension, and capability interfaces on SPIR-V ops.
- `ConvertToTargetEnv` reads `spirv.target_env` from a function and builds a `SPIRVConversionTarget`.
- Rewrite patterns convert synthetic test ops to SPIR-V atomic compare exchange, bit reverse, group ballot, module, subgroup ballot, and integer dot-product ops.

## Control Flow
The print pass walks functions and `spirv.GraphARMOp`, filtering for SPIR-V dialect operations and printing availability interfaces. The conversion pass requires a target environment attribute, populates a pattern set for synthetic test operation names, and applies partial conversion against SPIR-V target legality.

## Dependencies
- Func IR, SPIR-V attributes/ops/conversion target, Pass support, and dialect conversion through `applyPartialConversion`.

## Integration Points
- Registers `registerPrintSpirvAvailabilityPass()` and `registerConvertToTargetEnvPass()`.
- Provides both introspection and target-env legality testing hooks for SPIR-V lit tests.

## Risks
- Missing `spirv.target_env` is a hard pass failure in conversion mode.
- Printed availability order follows IR walk order and interface implementations.
- Synthetic rewrite patterns must stay aligned with test dialect operation names.

## Test/Build Signals
Test signals are printed SPIR-V version/extension/capability lines and success/failure of target-env-constrained conversion.

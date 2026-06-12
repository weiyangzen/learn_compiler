# Research: sources/llvm-project/mlir/test/lib/Dialect/SPIRV/TestEntryPointAbi.cpp

## Purpose
Tests attachment of SPIR-V entry point ABI attributes to GPU functions.

## Important APIs/Data Structures
- Options include `workgroup-size`, `subgroup-size`, and `target-width`.
- `TestSpirvEntryPointABIPass` is the pass wrapper.
- Uses SPIR-V TargetAndABI helpers and GPU dialect operations.

## Control Flow
The pass reads ABI options, walks GPU functions or launch-related ops, and attaches SPIR-V entry point ABI metadata describing workgroup/subgroup/target-width settings.

## Dependencies
- GPU IR, SPIR-V dialect, SPIR-V TargetAndABI utilities, and Pass support.

## Integration Points
- Registered by `registerTestSpirvEntryPointABIPass()`.
- Built by `MLIRSPIRVTestPasses`.

## Risks
- Option arity and values must match ABI expectations; malformed sizes can produce invalid attributes.
- ABI attachment is metadata-only and does not validate full SPIR-V lowering.

## Test/Build Signals
Test signal is expected `spirv.entry_point_abi`-style attributes on GPU functions/ops.

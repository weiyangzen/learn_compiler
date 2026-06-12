# Research: sources/llvm-project/mlir/include/mlir/Target/SPIRV/Deserialization.h

## Purpose
Declares SPIR-V binary-to-MLIR deserialization entry points and options.

## Important APIs/Data Structures
`spirv::DeserializationOptions` currently controls control-flow structurization. `deserialize(ArrayRef<uint32_t> binary, MLIRContext *, const DeserializationOptions &)` returns an owning `spirv::ModuleOp` or null on failure.

## Control Flow
The implementation parses SPIR-V words, validates module structure, maps IDs/types/ops into the SPIR-V dialect, optionally structurizes control flow into MLIR selection/loop ops, and reports diagnostics through the context.

## Dependencies
Depends on MLIR owning op refs/support, `MLIRContext`, and SPIR-V module op forward declaration.

## Integration Points
Integrated by import tools and pipelines that consume `.spv` binaries into MLIR SPIR-V dialect modules.

## Risks
Binary parsing is sensitive to malformed input, ID ordering, extension coverage, and control-flow reconstruction. Disabling structurization changes downstream pass expectations.

## Test/Build Signals
Signals include SPIR-V binary import tests, invalid-binary diagnostics, structurized/unstructured control-flow tests, and round-trip serialization/deserialization tests.

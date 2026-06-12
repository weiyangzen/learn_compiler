# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/Transforms/Passes.td

## Purpose
Defines the ArmSVE pass metadata consumed by MLIR pass TableGen.

## Important APIs/Data Structures
`LegalizeVectorStorage` is declared as a pass with an ArmSVE-specific command-line name and summary/description for vector storage legalization.

## Control Flow
Pass TableGen emits C++ pass declarations, registration helpers, C API registration stubs, and documentation from this metadata.

## Dependencies
It includes `mlir/Pass/PassBase.td` and depends on MLIR pass generation conventions.

## Integration Points
The generated snippets are included by `Passes.h` and pass implementation files, making the pass available to MLIR tools and pipelines.

## Risks
Changing the pass argument affects command-line compatibility. The description should match the implemented legality transformation to avoid misleading pipeline configuration.

## Test/Build Signals
Generated `Passes.h.inc`, C API includes, and `ArmSVEPasses` documentation are the expected build artifacts.

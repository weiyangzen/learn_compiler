# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/AMDGPU.h

## Purpose
This header declares C registration and type APIs for the AMDGPU dialect.

## Important APIs/Data Structures
It registers `AMDGPU`/`amdgpu` and exposes TDM-related types: `TDMBaseType`, `TDMDescriptorType`, and `TDMGatherBaseType`, with predicates, type IDs, constructors, and names.

## Control Flow
C clients register/load the dialect, then create or inspect AMDGPU TDM types using context and element/index type inputs. The header declares no implementation control flow.

## Dependencies
Dependencies are `mlir-c/IR.h` and generated AMDGPU transform pass declarations included at the end.

## Integration Points
It integrates AMDGPU dialect types and AMDGPU transform passes with C API clients.

## Risks
Risks include passing incompatible element or index types to constructors and assuming pass declarations are available without the generated include.

## Test/Build Signals
Build signals are successful inclusion of `mlir/Dialect/AMDGPU/Transforms/Passes.capi.h.inc` and exported type declarations.

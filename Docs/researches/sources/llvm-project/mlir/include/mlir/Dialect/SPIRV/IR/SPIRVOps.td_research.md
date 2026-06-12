# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVOps.td

## Purpose

This is the aggregate TableGen operation definition file for the SPIR-V dialect. It does not define individual operations directly; instead, it includes all category-specific SPIR-V operation definition files that contribute to generated op declarations.

## Important APIs/Data Structures

- Includes `SPIRVBase.td` first for common dialect definitions.
- Includes major op families: arithmetic, atomic, barrier, bit, cast, composite, control flow, cooperative matrix, Intel extensions, GL, graph, group, image, integer dot product, logical, matrix, memory, mesh, misc, non-uniform, primitive, CL, structure, and TOSA ops.
- Includes `mlir/Interfaces/SideEffectInterfaces.td` after the SPIR-V op files for side-effect trait/interface support.
- The file-level note documents the auto-generation workflow and the requirement that ops be separated by `// -----` markers in category files.

## Control Flow

There is no operation control flow in this file. Its control flow is build-time include ordering for `mlir-tblgen`; included files contribute definitions to the generated SPIR-V operation set.

## Dependencies

This file depends on every listed SPIR-V TableGen operation category and on the side-effect interface definitions. It is the source consumed by SPIR-V op generation targets to produce `SPIRVOps.h.inc` and related generated artifacts.

## Integration Points

`SPIRVOps.h` includes the generated C++ declarations produced from this aggregate file. Any new SPIR-V operation category must be included here to become part of the dialect's generated operation classes. The listed work-item files `SPIRVMemoryOps.td`, `SPIRVMeshOps.td`, `SPIRVMiscOps.td`, `SPIRVNonUniformOps.td`, `SPIRVPrimitiveOps.td`, `SPIRVStructureOps.td`, and `SPIRVTosaOps.td` are all integrated through this file.

## Risks

- Omitting a category include prevents its ops from being generated even if the category file exists.
- Include order can matter when a file expects base classes, constraints, or attributes from earlier includes.
- The auto-generation note means manual edits to generated summary/description sections in included op definitions may be overwritten by regeneration tools.

## Test/Build Signals

The strongest signal is successful `mlir-tblgen` generation of SPIR-V op declarations and successful C++ compilation of users including `SPIRVOps.h`. Missing include or ordering problems usually appear as unresolved TableGen classes, traits, constraints, or C++ declarations.

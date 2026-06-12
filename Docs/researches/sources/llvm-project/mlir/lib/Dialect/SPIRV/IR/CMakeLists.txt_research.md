# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/CMakeLists.txt

## Purpose

This CMake file defines the SPIR-V dialect IR library and its generated canonicalization include. It is the primary build target for handwritten and generated SPIR-V IR implementation.

## Important APIs/data structures

- `mlir_tablegen(SPIRVCanonicalization.inc -gen-rewriters)` generates rewrite patterns from `SPIRVCanonicalization.td`.
- `add_public_tablegen_target(MLIRSPIRVCanonicalizationIncGen)` exposes the generated canonicalization include.
- `add_mlir_dialect_library(MLIRSPIRVDialect ...)` builds the SPIR-V dialect library from operation groups, attributes, canonicalization, parsing, types, availability, and ABI files.
- Dependencies include SPIR-V generated attribute, enum, availability, image-interface, op, and canonicalization targets.

## Control Flow

CMake first configures TableGen for canonicalization rewrites, then declares the public generation target, then registers `MLIRSPIRVDialect` with all source files and dependencies. Public link libraries make IR, parser, transforms, support, interfaces, and related dialects available to clients.

## Dependencies

Generated dependencies include `MLIRSPIRVAttributeIncGen`, `MLIRSPIRVAttrUtilsGen`, `MLIRSPIRVAvailabilityIncGen`, `MLIRSPIRVCanonicalizationIncGen`, `MLIRSPIRVEnumAvailabilityIncGen`, `MLIRSPIRVEnumsIncGen`, `MLIRSPIRVImageInterfacesIncGen`, and `MLIRSPIRVOpsIncGen`. Public links include `MLIRControlFlowInterfaces`, `MLIRFunctionInterfaces`, `MLIRIR`, `MLIRParser`, `MLIRSideEffectInterfaces`, `MLIRSPIRVImageInterfaces`, `MLIRSupport`, `MLIRTransforms`, and `MLIRUBDialect`.

## Integration Points

The target is consumed by SPIR-V transforms, conversion pipelines, parsers, and dialect clients. Source membership here determines which operation groups and support files are part of the SPIR-V IR implementation.

## Risks

The library is generated-code heavy; missing a TableGen dependency can cause parallel build races. Removing a source file from this target can break generated op method definitions or dialect registration. Adding new operation groups requires both source inclusion and correct generated dependency/link wiring.

## Test/build signals

Build signals include successful generation of `SPIRVCanonicalization.inc` and successful linking of `MLIRSPIRVDialect`. Tests should cover SPIR-V parser/printer, verifier, availability, canonicalization, image interfaces, and conversion users that link this target.

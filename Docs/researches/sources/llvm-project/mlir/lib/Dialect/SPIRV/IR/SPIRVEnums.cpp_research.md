# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVEnums.cpp

## Purpose
This file provides generated SPIR-V enum utilities and hand-written availability relationship helpers for implied extensions, implied capabilities, and decoration attribute naming.

## Important APIs/data structures
Important public functions are `spirv::getImpliedExtensions(Version)`, `spirv::getRecursiveImpliedCapabilities(Capability)`, and `spirv::getDecorationString(Decoration)`. It includes generated enum utilities from `SPIRVEnums.cpp.inc`, enum availability data from `SPIRVEnumAvailability.cpp.inc`, and direct capability implications from `SPIRVCapabilityImplication.inc`.

## Control Flow
`getImpliedExtensions` switches on SPIR-V version and returns static extension arrays accumulated by version. `getRecursiveImpliedCapabilities` seeds a `SetVector` with direct implications, then iterates through the growing set to include transitively implied capabilities. `getDecorationString` converts generated CamelCase decoration spellings into snake_case MLIR attribute names.

## Dependencies
It depends on `SPIRVEnums.h`, LLVM `SetVector`, LLVM string conversion helpers, and generated SPIR-V enum/inc files.

## Integration Points
Availability checks in SPIR-V attributes, ops, target environments, and validators use these enum utilities. `SPIRVDialect::getAttributeName` delegates to `getDecorationString`, and variable decoration parsers/printers depend on the same snake_case naming convention.

## Risks
Version-to-extension implication lists are manually encoded from the SPIR-V spec appendix and can become stale when enum definitions update. Recursive capability expansion is intentionally simple and may be a performance concern if used in hot paths with large capability graphs.

## Test/build signals
Build requires all generated enum and capability include files. Tests should validate enum stringify/symbolize round trips, version-implied extension sets, recursive capability closure, and decoration name conversion used in textual IR attributes.

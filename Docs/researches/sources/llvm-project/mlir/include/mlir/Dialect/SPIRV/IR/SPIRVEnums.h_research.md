# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVEnums.h

## Purpose
Declares SPIR-V enum types and enum utility APIs for MLIR C++ code. It wraps generated enum definitions and availability queries, then adds hand-written helper declarations for implied extensions/capabilities and decoration string conversion.

## Important APIs/Data Structures
The file forward-declares `Version`, `Extension`, and `Capability` enum classes, includes generated `SPIRVEnums.h.inc` and `SPIRVEnumAvailability.h.inc`, and declares `getImpliedExtensions`, `getDirectImpliedCapabilities`, `getRecursiveImpliedCapabilities`, and `getDecorationString`.

## Control Flow
No implementation logic is present. The intended control flow is in callers: query implied extensions for a target version, query direct or recursive implied capabilities for a capability, or convert `Decoration` enum values to MLIR attribute spelling.

## Dependencies
The header includes builtin attributes, MLIR support utilities, `DenseMapInfo`, and `StringRef`. It depends on generated TableGen enum and availability headers for concrete enum classes and query declarations.

## Integration Points
This is a central include for SPIR-V dialect code that needs enum values, symbolization/stringification helpers, or availability checks. The availability include integrates enum metadata with target environment validation, capability inference, and serialization decisions.

## Risks
Forward declarations must stay consistent with generated enum underlying types. Implied capability and extension helpers are important for target validation; incorrect data can either reject legal modules or omit required declarations. `getDecorationString` must stay aligned with MLIR's attribute naming conventions, especially because it intentionally uses snake_case rather than raw SPIR-V spelling.

## Test/Build Signals
Build signals include successful inclusion before and after generated headers and correct linkage to implementations of the declared helpers. Test signals should cover enum stringify/parse behavior from generated code, availability queries, recursive capability implication, and decoration string conversion for representative decorations.

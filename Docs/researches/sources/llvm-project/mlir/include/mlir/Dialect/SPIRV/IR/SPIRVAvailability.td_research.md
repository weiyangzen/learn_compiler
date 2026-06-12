# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVAvailability.td

## Purpose
This TableGen file defines the generic framework used to describe SPIR-V operation availability dimensions, especially minimum and maximum SPIR-V version requirements.

## Important APIs/Data Structures
`Availability` is the base record with fields controlling generated op interfaces and query functions: namespace, interface name, description, return type, query function name, merge action, initializer, instance type, instance preparation, and instance expression. `MinVersionBase` and `MaxVersionBase` specialize the framework for enum-backed SPIR-V version requirements. Minimum versions merge by taking the maximum required version; maximum versions merge by taking the minimum allowed version.

## Control Flow
There is no executable control flow, but the `mergeAction` code snippets are emitted into generated C++ availability interface implementations. When an operation has multiple availability instances, generated code initializes an overall requirement and merges each instance according to the class-specific action.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It relies on TableGen enum attribute records passed to `MinVersionBase` and `MaxVersionBase`, normally provided by SPIR-V base definitions. Generated consumers are declared in the SPIR-V IR CMake TableGen steps.

## Integration Points
SPIR-V op files use concrete availability wrappers, derived from these bases, to annotate operations with version requirements. The CMake generation for `SPIRVAvailability.h.inc`, `.cpp.inc`, and `SPIRVOpAvailabilityImpl.inc` consumes these records. Target environment legality checks combine operation requirements with the target version/capability/extension triple.

## Risks
The merge semantics are correctness-critical. Minimum version must choose the newest required version, while maximum version must choose the oldest cap; reversing either would allow invalid ops or reject valid ones. Optional return values require careful handling of "no requirement" versus an actual version. The generated C++ strings must remain valid as enum namespaces or names change.

## Test/Build Signals
Build signals include successful generation of availability interface declarations and definitions. Tests should cover operations with no version requirement, single min/max requirements, and merged requirements from multiple traits or operands. Target environment legality tests should reject ops outside their declared version interval.

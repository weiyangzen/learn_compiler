# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVAttributes.h

## Purpose
This header declares SPIR-V dialect-specific attributes used for target environment, ABI, version/capability/extension triples, and interface variables. It combines generated attribute definitions with hand-written attribute classes and accessors.

## Important APIs/Data Structures
The header includes generated attribute definitions through `GET_ATTRDEF_CLASSES` and `SPIRVAttributes.h.inc`, then generated enum-name helpers through `SPIRVAttrUtils.inc`. Hand-written classes include `InterfaceVarABIAttr`, `VerCapExtAttr`, and `TargetEnvAttr`. `InterfaceVarABIAttr` stores descriptor set, binding, and optional storage class. `VerCapExtAttr` stores a SPIR-V version plus arrays of capabilities and extensions with mapped iterators. `TargetEnvAttr` combines a `VerCapExtAttr`, resource limits, client API, vendor, device type, and device ID.

## Control Flow
The header declares constructors, getters, mapped iterators, and invariant verification methods. Attribute construction and verification are implemented elsewhere. Iterators map raw `ArrayAttr` entries to typed `Extension` and `Capability` enum values when clients traverse them.

## Dependencies
The file includes `SPIRVTypes.h`, MLIR builtin attributes, and LLVM support utilities. It forward declares SPIR-V enum classes (`Capability`, `DeviceType`, `Extension`, `Vendor`, `Version`) and storage detail classes. It depends on generated files from `SPIRVAttributes.td` and `SPIRVBase.td` via the CMake TableGen pipeline.

## Integration Points
Lowering pipelines attach ABI and target environment attributes to operations or modules. Availability checking reads version, capabilities, and extensions from `TargetEnvAttr`. Generated resource limit attributes from `SPIRVAttributes.td` are used by `TargetEnvAttr`. Utility helpers connect enum values to attribute names used in SPIR-V operations.

## Risks
Incorrect invariant verification can admit invalid descriptor sets, bindings, storage classes, or target triples. Capability and extension arrays must remain type-safe because they drive legality decisions. The default unknown device ID is a sentinel; clients must not treat it as a real device. Changes to generated attribute layouts can break ABI for C++ users.

## Test/Build Signals
Build signals include successful generation and inclusion of `SPIRVAttributes.h.inc` and `SPIRVAttrUtils.inc`. Tests should cover parsing/printing target environment and ABI attributes, invariant failures for malformed attributes, typed iteration over extensions/capabilities, and availability checks driven by `TargetEnvAttr`.

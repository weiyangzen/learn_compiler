# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/DLTIAttrs.td

## Purpose
Defines DLTI attribute classes for data layout entries/specs, maps, and target system/device information.

## Important APIs/Data Structures
Important defs include `DLTIAttr`, `DLTI_DataLayoutEntryAttr`, `DLTI_DataLayoutSpecAttr`, `DLTI_MapAttr`, `DLTI_TargetSystemSpecAttr`, and target-device related attributes later in the file. These implement interfaces such as `DataLayoutEntryInterface`, `DataLayoutSpecInterface`, `DLTIQueryInterface`, `TargetSystemSpecInterface`, and `TargetDeviceSpecInterface`.

## Control Flow
TableGen generates attribute storage/accessors, verifiers, custom assembly hooks, and interface glue. Query methods scan entries or delegate to interface query helpers; system specs can resolve device IDs to device spec attributes.

## Dependencies
Includes `DLTI.td`, data layout interfaces, and attribute/type base support.

## Integration Points
Generated attributes are included by `DLTI.h`, attached to operations as DLTI metadata, and queried by transform ops, data-layout interfaces, and lowering code.

## Risks
Entry key compatibility, custom storage, and nested query semantics are sensitive. Verifiers must ensure keys and values implement the promised interfaces, or later query code can fail unexpectedly.

## Test/Build Signals
Build signals are generated `DLTIAttrs.*.inc` files. Tests should parse/print all DLTI attributes, verify invalid key/value combinations, combine layout specs, and query nested target maps.

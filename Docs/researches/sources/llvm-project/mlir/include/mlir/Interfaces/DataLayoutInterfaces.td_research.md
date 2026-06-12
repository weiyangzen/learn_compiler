# Research: sources/llvm-project/mlir/include/mlir/Interfaces/DataLayoutInterfaces.td

## Purpose
This TableGen file defines MLIR's data layout interface family: queryable layout attributes, layout entry/spec attributes, target device/system specs, data-layout-bearing operations, data-layout-aware types, and dialect hooks for layout identifiers. It is the ODS contract used to generate C++ interface declarations for the data layout subsystem.

## Important APIs/Data Structures
Key interfaces are `DLTIQueryInterface`, `DataLayoutEntryInterface`, `DataLayoutSpecInterface`, `TargetDeviceSpecInterface`, `TargetSystemSpecInterface`, `DataLayoutOpInterface`, `DataLayoutTypeInterface`, and `DataLayoutDialectInterface`. Important types referenced but defined elsewhere include `DataLayoutEntryKey`, `DataLayoutEntryListRef`, `DataLayoutIdentifiedEntryMap`, `DataLayout`, `TypeSize`, and `TypeID`.

## Control Flow
Layout queries generally flow from `DataLayout` through `DataLayoutOpInterface` static hooks, which dispatch to default helpers or type-specific `DataLayoutTypeInterface` methods. Specs expose entries, bucket entries by type/identifier, verify each entry, and combine nested specs. Target-system queries route string keys to device specs, and device specs route string keys to property entries.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on generated interface support from MLIR TableGen. Default implementations call C++ helpers in `mlir::detail`, such as `verifyDataLayoutSpec`, `filterEntriesForType`, `getDefaultTypeSizeInBits`, and related memory-space/default-query helpers.

## Integration Points
Operations implementing `DataLayoutOpInterface` must be `IsolatedFromAbove` and can carry data layout and target system specifications. Types implement `DataLayoutTypeInterface` to customize size, alignment, index bitwidth, compatibility, and entry verification. Dialects implement `DataLayoutDialectInterface` to verify and combine identifier-keyed entries.

## Risks
The contracts rely on idempotent static query methods and verified entry lists; inconsistent default values or non-idempotent hooks can poison cached layout queries. Compatibility of nested specs is delegated to types and dialects, so weak implementations can allow invalid layout nesting. Several defaults return success or identity behavior, which is safe only when dialects/types truly have no extra invariants.

## Test/Build Signals
Build success requires TableGen generation of the corresponding data layout interface headers and definitions. Useful tests should exercise duplicate-key verification, nested spec combination, type-specific size/alignment dispatch, identifier-keyed dialect verification, target device lookup by `device_id`, and fallback defaults for built-in or unsupported types.

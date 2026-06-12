# Research: sources/llvm-project/mlir/include/mlir-c/ExtensibleDialect.h

## Purpose
This header exposes C APIs for MLIR extensible dialect features, including dynamic operation traits, dynamic type definitions, and dynamic attribute definitions.

## Important APIs/Data Structures
- Opaque handles: `MlirDynamicOpTrait`, `MlirDynamicTypeDefinition`, and `MlirDynamicAttrDefinition`.
- Built-in dynamic traits include terminator and no-terminator traits.
- `MlirDynamicOpTraitCallbacks` defines construct, destruct, operation verification, and region verification hooks.
- Dynamic type and attribute APIs instantiate definitions with attribute parameters and query definition metadata.

## Control Flow
Clients create or look up traits/definitions, attach traits to registered dynamic operation names, instantiate dynamic types or attributes from definitions, and query parameters or owner dialects. Custom trait callbacks run during verification.

## Dependencies
It depends on `mlir-c/IR.h` for dialect, type, attribute, operation, and context handles and `mlir-c/Support.h` for exported declarations.

## Integration Points
The header connects C clients to MLIR's extensible dialect infrastructure, allowing runtime-defined operations, types, and attributes to participate in verification and dialect ownership.

## Risks
Traits can only be attached to registered dynamic dialect operations, and ownership of attached traits transfers to the operation name. Callback lifetime and `userData` ownership must be managed carefully.

## Test/Build Signals
Tests should verify extensible dialect detection, definition lookup, dynamic type/attribute construction, parameter access, trait attachment, custom verification callbacks, and trait destruction for unattached traits.

# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVAttributes.cpp

## Purpose

`SPIRVAttributes.cpp` implements SPIR-V dialect attributes for interface variable ABI, version/capability/extension triples, and target environments, plus parsing, printing, storage classes, generated attribute registration, and attribute utility inclusion.

## Important APIs/data structures

- Storage classes: `InterfaceVarABIAttributeStorage`, `VerCapExtAttributeStorage`, and `TargetEnvAttributeStorage`.
- `InterfaceVarABIAttr` stores descriptor set, binding, and optional storage class.
- `VerCapExtAttr` stores SPIR-V version, capabilities, and extensions and exposes typed iterators.
- `TargetEnvAttr` stores the VCE triple, client API, vendor, device type/id, and resource limits.
- Parsing helpers include `parseKeywordList()`, `parseInterfaceVarABIAttr()`, `parseVerCapExtAttr()`, and `parseTargetEnvAttr()`.
- Dialect hooks include `SPIRVDialect::parseAttribute()`, `printAttribute()`, and `SPIRVDialect::registerAttributes()`.

## Control Flow

Attribute construction converts typed enum inputs to integer or string MLIR attributes and interns them in custom storage. Invariant verification checks integer widths, known storage classes, known capabilities, and known extensions. Parsing first attempts the generated attribute parser, then dispatches custom keywords for `target_env`, `vce`, and `interface_var_abi`. Printing mirrors the custom textual forms, including optional client API and vendor/device fields for target environments.

## Dependencies

The file depends on SPIR-V attribute, dialect, and type headers, MLIR builders and dialect implementation support, LLVM `TypeSwitch`, and interleaving utilities. It includes generated `SPIRVAttrUtils.inc` and `SPIRVAttributes.cpp.inc`.

## Integration Points

These attributes are central to SPIR-V target-environment validation, ABI lowering, interface variable metadata, and dialect parsing/printing. `TargetEnvAttr` is used by conversion and availability logic to decide legal SPIR-V versions, extensions, capabilities, and resource limits.

## Risks

Unknown enum spellings must be rejected consistently during parsing and invariant verification. Attribute storage keys mix attributes and raw enum values, so construction order and equality must stay stable. Target environment parsing has several optional fields; accepting malformed commas or unknown vendor/device strings could produce misleading diagnostics or invalid target metadata.

## Test/build signals

Tests should round-trip `#spirv.interface_var_abi`, `#spirv.vce`, and `#spirv.target_env`, reject unknown versions/capabilities/extensions/storage classes/vendors/devices, and verify resource-limit parsing. Build signal is successful generation and inclusion of SPIR-V attribute utility and attribute definition files.

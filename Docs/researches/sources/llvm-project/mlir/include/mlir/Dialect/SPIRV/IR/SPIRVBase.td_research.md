# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVBase.td

## Purpose

`SPIRVBase.td` is the central TableGen foundation for MLIR's SPIR-V dialect. It defines the `spirv` dialect record, shared enum/bit-enum attribute wrappers, availability interfaces, target metadata attributes, SPIR-V extension/capability/opcode enumerants, generic SPIR-V operation base classes, vendor and extended-instruction op bases, fast-math/TOSA helper attributes, and one common execution-scope predicate trait.

The file is intentionally both hand-authored infrastructure and generated SPIR-V-spec data. Later SPIR-V op definition files include this file to inherit common operation shape, serialization metadata, availability querying, and generated C++ namespace/attribute conventions.

## Important APIs and Data Structures

The primary dialect definition is `SPIRV_Dialect`, with dialect name `spirv`, C++ namespace `::mlir::spirv`, default type printer/parser support, constant materialization, and dialect-level attribute/region verification hooks. Its extra C++ declaration exposes `registerAttributes()`, `registerTypes()`, `getAttributeName(Decoration)`, and custom attribute parse/print hooks.

The attribute wrapper classes are:

- `SPIRV_BitEnum` and `SPIRV_BitEnumAttr`, wrapping MLIR bit enum attributes as 32-bit SPIR-V enums in the `::mlir::spirv` namespace.
- `SPIRV_I32Enum` and `SPIRV_I32EnumAttr`, wrapping ordinary 32-bit enum attributes with the same namespace and `<value>` assembly spelling.

Availability is modeled with SPIR-V-specific TableGen classes:

- `MinVersion` and `MaxVersion`, based on `MinVersionBase` and `MaxVersionBase`, generate `getMinVersion()` and `getMaxVersion()` query interfaces returning `mlir::spirv::Version`.
- `Extension` generates `getExtensions()` with nested `SmallVector<ArrayRef<Extension>, 1>` semantics where outer entries are conjunctive and inner entries are disjunctive.
- `Capability` similarly generates `getCapabilities()` for SPIR-V capabilities.
- `QueryMinVersionInterface`, `QueryMaxVersionInterface`, `QueryExtensionInterface`, and `QueryCapabilityInterface` are explicit op interfaces declared for SPIR-V ops.

The broad enum data structures include `SPIRV_VersionAttr`, `SPIRV_DeviceTypeAttr`, `SPIRV_VendorAttr`, `SPIRV_ClientAPIAttr`, `SPIRV_ExtensionAttr`, many `SPIRV_C_*` capability cases, many other SPIR-V spec enum cases, and `SPIRV_OpcodeAttr`. The generated enum section also includes the bit-instruction opcode cases used by `SPIRVBitOps.td`, such as `SPIRV_OC_OpShiftRightLogical`, `SPIRV_OC_OpBitwiseAnd`, `SPIRV_OC_OpBitFieldInsert`, `SPIRV_OC_OpBitReverse`, and `SPIRV_OC_OpBitCount`.

The operation base hierarchy is:

- `SPIRV_Op`, the base for all SPIR-V ops, adding the availability query interfaces, default SPIR-V 1.0 to 1.6 availability, empty extension/capability requirements, custom assembly/verifier defaults, opcode metadata, and autogeneration switches for availability and serialization.
- `SPIRV_UnaryOp`, defining one scalar-or-vector operand and one scalar-or-vector result with a simple `$operand : type($operand)` assembly format.
- `SPIRV_BinaryOp`, defining two scalar-or-vector operands and one scalar-or-vector result.
- `SPIRV_ExtInstOp`, for extended instruction sets that share `OpExtInst` rather than having a direct opcode dispatch entry.
- `SPIRV_VendorOp` plus `SPIRV_ExtVendorOp`, `SPIRV_KhrVendorOp`, `SPIRV_IntelVendorOp`, `SPIRV_NvVendorOp`, and `SPIRV_ArmVendorOp`, which map MLIR mnemonic spelling to vendor-suffixed SPIR-V opcode names.

Additional shared definitions include `SPIRV_FPFastMathModeAttr`, TOSA extension attributes for accumulator, resize, NaN propagation, and rounding modes, and `SPIRV_ExecutionScopeAttrIs`, a `PredOpTrait` checking an operation property's scope attribute against allowed `mlir::spirv::Scope` values.

## Control Flow

This file has no runtime algorithm in the usual C++ sense; its control flow is TableGen-driven code generation. Including files consume the definitions, then MLIR TableGen emits dialect declarations, enum attributes, op classes, interfaces, parsers/printers, verification hooks, and serialization metadata.

The effective generation flow is:

1. Define the `spirv` dialect and its C++ integration hooks.
2. Define SPIR-V enum attribute wrappers so later enum cases consistently generate into `::mlir::spirv`.
3. Define availability cases and interfaces used by all SPIR-V ops and by enum cases with version/extension/capability constraints.
4. Populate target, extension, capability, decoration, execution mode, opcode, and other SPIR-V spec enumerants.
5. Define operation base classes and metadata fields that downstream op files specialize.
6. Define smaller shared attributes and predicate traits used by specific SPIR-V operation groups.

`SPIRV_Op` is the main control point for operation generation. Unless a derived op overrides fields, it receives generated availability methods, generated serialization hooks, direct opcode naming via `spirvOpName = "Op" # mnemonic`, custom parse/print expectations, and a verifier requirement.

## Dependencies

The file directly includes:

- `mlir/IR/EnumAttr.td` for enum and bit-enum attribute infrastructure.
- `mlir/IR/OpBase.td` for dialect, operation, trait, type, and predicate TableGen constructs.
- `mlir/Dialect/SPIRV/IR/SPIRVAvailability.td` for availability base classes.

It depends conceptually on generated and hand-written C++ in the SPIR-V dialect implementation for dialect registration, type/attribute registration, attribute parsing/printing, operation verification, and serialization/deserialization specialization. Type constraints referenced by derived op bases, such as `SPIRV_ScalarOrVectorOf`, are expected to be visible through SPIR-V TableGen include structure.

## Integration Points

All SPIR-V operation TableGen files are expected to include this base file directly or indirectly. `SPIRVBitOps.td` directly uses `SPIRV_Op`, `SPIRV_UnaryOp`, `SPIRV_BinaryOp`, `SPIRV_Integer`, availability classes, capability cases, and traits that this file makes available.

Generated enum attributes integrate with `SPIRVEnums.h` and dialect attribute parsing/printing. Operation definitions integrate with `SPIRVOps.h` and implementation files that provide custom assembly formats, verifiers, folders, and serializer/deserializer behavior where autogeneration is insufficient.

The `availability` lists integrate with target-environment checks. Version, extension, and capability queries allow passes, verifiers, and serializers to determine whether an op or enum case is legal for a target SPIR-V environment.

The opcode enum integrates with binary serialization dispatch. `hasOpcode`, `spirvOpName`, and `autogenSerialization` together decide whether generated serializer/deserializer dispatch can map an MLIR op to a SPIR-V binary instruction automatically.

## Risks

Because much of the file mirrors the SPIR-V specification, numeric enum drift is a major risk. Incorrect capability, extension, opcode, or decoration numbers would silently affect parsing, printing, target legality, and binary serialization.

The availability wrappers encode conjunction/disjunction semantics through nested vectors. Misunderstanding this shape can make an op too permissive or too restrictive for target environments. The file also notes that returning `SmallVector<ArrayRef<...>>` is not ideal, so consumers must be careful about static storage and reference lifetimes in generated code.

`SPIRV_Op` gives every op several default behaviors: SPIR-V 1.0 through 1.6 availability, no required extensions or capabilities, direct opcode presence, generated serialization, custom assembly, and verifier presence. Derived ops must override these defaults when they do not match the SPIR-V instruction. Missing overrides can create generated build failures or behavioral mismatches.

The generated enum section is marked as generated from the SPIR-V spec and not for manual editing. Local edits there risk being overwritten by regeneration or creating inconsistency with upstream generation scripts.

## Test and Build Signals

The strongest build signal is successful MLIR TableGen generation for SPIR-V dialect headers and implementation fragments. Breakage would usually appear as duplicate enum symbols, invalid TableGen constraints, missing interface methods, invalid generated C++ namespace references, or serializer dispatch generation failures.

Useful downstream signals include compiling SPIR-V dialect libraries, running SPIR-V dialect parser/printer tests, running target-environment legality tests, and running serialization/deserialization tests that depend on `SPIRV_OpcodeAttr` and op availability methods.

For changes to enum values or availability lists, targeted tests should cover the affected textual attribute spelling, target environment verification, and binary round-trip behavior. For changes to `SPIRV_Op` defaults or op base classes, broad SPIR-V dialect TableGen and compile coverage is necessary because every operation group can inherit the behavior.

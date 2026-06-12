# Research: sources/llvm-project/mlir/tools/mlir-tblgen/SPIRVUtilsGen.cpp

## Purpose
`SPIRVUtilsGen.cpp` provides several SPIR-V-specific `mlir-tblgen` backends. It generates availability interfaces and implementations, enum availability query functions, SPIR-V serialization/deserialization functions, enum attribute utility functions, and capability implication helpers from SPIR-V TableGen records.

## Important APIs/Data Structures
The local `Availability` wrapper exposes fields from TableGen `Availability` records: interface namespace/name/description, query function name and return type, merge code, initializer, instance type, preparation code, and concrete instance. Serialization paths use `Operator`, `Attribute`, `NamedAttribute`, `NamedTypeConstraint`, `EnumInfo`, and `EnumCase`. The `constantIdEnumAttrs` array identifies enum attributes encoded through SPIR-V constant IDs instead of plain enum words.

## Control Flow
Availability interface declaration and definition generators deduplicate direct availability superclasses, then emit one interface per class. Enum availability generation groups enum cases by availability class and emits declarations/definitions for int and bit enum query helpers. Serialization generation emits template specializations for each `SPIRV_Op` with `autogenSerialization`, dispatch functions for normal and extended instructions, argument/result/decorations handling, and macro-gated `GET_SERIALIZATION_FNS`/`GET_DESERIALIZATION_FNS` sections. Attribute utilities emit `attributeName<EnumClass>()` specializations. Operation availability implementations merge op-level requirements and enum-attribute case requirements. Capability implication generation emits a switch over `spirv::Capability`.

## Dependencies
The file depends on MLIR TableGen wrappers, `CodeGenHelpers`, `Format`, `EnumInfo`, LLVM ADTs, raw streams, and TableGen diagnostics. Generated code assumes SPIR-V dialect operation classes, serializer/deserializer internals, `spirv::Opcode`, `spirv::Capability`, op interfaces, enum attributes, `ArrayRef`, `SmallVector`, `StringRef`, and MLIR builders.

## Integration Points
Registered actions include `gen-avail-interface-decls`, `gen-avail-interface-defs`, `gen-spirv-enum-avail-decls`, `gen-spirv-enum-avail-defs`, `gen-spirv-serialization`, `gen-spirv-attr-utils`, `gen-spirv-avail-impls`, and `gen-spirv-capability-implication`. They feed generated headers and implementation fragments used by the SPIR-V dialect, serializer, deserializer, and availability checking utilities.

## Risks
The generator assumes availability records have exactly one direct superclass. Serialization has strict SPIR-V grammar assumptions: ops may have at most one result, variable-length deserialization operands must be last, and unsupported attribute kinds trigger fatal TableGen errors. Enum bit availability asserts a single bit at query time. Raw merge/preparation snippets from TableGen are emitted directly and can cause generated C++ failures.

## Test/Build Signals
Signals include successful generation and compilation of SPIR-V dialect utilities, serializer/deserializer tests for ordinary and extended instructions, enum availability tests, and capability implication checks. Attribute-kind changes in SPIR-V TableGen should be validated by rebuilding generated serialization code.

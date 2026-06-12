# Research: sources/llvm-project/mlir/tools/mlir-tblgen/EnumPythonBindingGen.cpp

## Purpose
`EnumPythonBindingGen.cpp` generates Python enum classes and attribute builder registrations for MLIR ODS enum attributes.

## Important APIs/Data Structures
The generator registers `gen-python-enum-bindings`. It uses `EnumInfo`, `EnumCase`, `Attribute`, `AttrOrTypeDef`, and the shared `dialectNameStorage` declared in `OpPythonBindingGen.cpp` for `-bind-dialect` filtering. Helper functions include `makePythonEnumCaseName`, `emitEnumClass`, `emitAttributeBuilder`, `emitDialectEnumAttributeBuilder`, and `emitPythonEnums`.

## Control Flow
`emitPythonEnums` emits a fixed Python header, then walks `EnumInfo` records to emit `IntEnum` or `IntFlag` classes with `__str__` methods. It emits integer attribute builders for enum attributes. It then walks `EnumAttr` records, filters by `-bind-dialect` when set, validates mnemonics, accepts only two assembly formats, and emits dialect enum attribute builders that parse textual attributes from Python.

## Dependencies
The file depends on `OpGenHelpers.h` for Python reserved-word handling, MLIR TableGen enum/attribute/dialect wrappers, `GenInfo`, LLVM command-line support, format utilities, and TableGen records.

## Integration Points
The generated Python module imports `_ods_common._cext`, `register_attribute_builder`, and `ir` support. Its builders integrate with Python operation builders so enum values can be converted automatically to MLIR attributes.

## Risks
Only assembly formats `` `<` $value `>` `` and `$value` are supported for dialect enum attributes. Duplicate enum builders can occur across dialects sharing included enum definitions, so plain enum attribute builders use `allow_existing=True`; dialect builders are filtered by `-bind-dialect` to avoid conflicts. Python names are only adjusted for reserved words, so unusual symbols may still be invalid if upstream enum symbols are not Python-compatible.

## Test/Build Signals
Build coverage comes from `mlir-tblgen`. Functional signals are `-gen-python-enum-bindings` tests and Python binding tests that import generated enum classes, stringify `IntEnum`/`IntFlag` values, and use registered attribute builders for enum-valued operation attributes.

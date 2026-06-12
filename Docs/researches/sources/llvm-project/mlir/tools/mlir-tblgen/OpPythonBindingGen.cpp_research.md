# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpPythonBindingGen.cpp

## Purpose
`OpPythonBindingGen.cpp` generates Python binding classes for MLIR operations from ODS `Op` records. For a selected dialect, it emits a Python module with dialect registration, one `OpView` subclass per op, adaptors, default builders, operand/result/attribute/region accessors, value-style helper builders, and type annotations where mappings are known.

## Important APIs and Data Structures
- Built-in maps:
  - `builtinTypeMappings`: C++ MLIR type constraints to Python IR type annotations.
  - `builtinAttrTypeMappings`: TableGen attribute def names to Python raw builder input types.
  - `pythonTypeMap` and `pythonAttrTypeMap`: populated from built-ins plus TableGen `PythonTypeName` and `PythonAttrType` records.
- Command-line options:
  - `-bind-dialect`: required dialect namespace to emit.
  - `-dialect-extension`: optional dialect extension prefix that changes emitted dialect import behavior.
- Name helpers:
  - `isODSReserved`
  - `sanitizeName`
  - shared `isPythonReserved` from `OpGenHelpers.cpp`
- Accessor generators:
  - `emitElementAccessors`, `emitOperandAccessors`, `emitResultAccessors`, `emitAdaptorOperandAccessors`
  - `emitAttributeAccessors`, `emitAdaptorAttributeAccessors`
  - `emitRegionAccessors`
- Builder generators:
  - `emitDefaultOpBuilder`
  - `populateBuilderArgsResults`, `populateBuilderArgs`, `populateBuilderArgsSuccessors`
  - `populateBuilderLinesOperand`, `populateBuilderLinesAttr`, `populateBuilderLinesResult`, `populateBuilderLinesSuccessors`, `populateBuilderRegions`
  - `emitValueBuilder`
- `emitOpBindings`: emits all Python code for one operation.
- `emitAllOps`: generator entry point registered as `gen-python-op-bindings`.

## Control Flow
`emitAllOps` validates that `-bind-dialect` was provided, populates both type maps, emits the module header, emits either a dialect class or extension import, then iterates all TableGen `Op` definitions. For each op whose dialect name matches the requested dialect, it constructs an `Operator` and calls `emitOpBindings`.

`emitOpBindings` emits the Python class registration, optional docstring, segment specs for attr-sized operand/result segments, region spec, default `__init__` builder, named operand/attribute/result/region accessors, adaptor class and adaptor accessors, and a value-style helper function.

`emitElementAccessors` handles operand/result indexing. It supports simple fixed groups, one variable-length group inferred from total length, equally sized variadic groups via `SameVariadic*Size`, and attribute-sized groups via `AttrSized*Segments`. Unsupported multi-variadic layouts produce a fatal error.

Builder generation builds a Python signature from result types, intermixed operands/attributes, successors, variadic region counts, and trailing `loc`/`ip`. Optional operands and optional/default-valued attributes become keyword-only arguments. Builder lines populate `operands`, `attributes`, `results`, successors, and region counts before calling the generic `OpView` initializer.

Result type handling can omit explicit result arguments when traits or interfaces allow inference: `SameOperandsAndResultType`, `FirstAttrDerivedResultType`, or `InferTypeOpInterface`. Otherwise result type arguments are added to the Python constructor.

Attribute generation emits properties with getters/setters/deleters. Unit attributes are represented as booleans, optional attributes return `Optional[...]`, and builder code can convert raw Python values through `_ods_ir.AttrBuilder` when a matching builder is registered.

## Dependencies
- Local helper: `OpGenHelpers.h` for Python reserved-name checking.
- MLIR APIs: `IndentedOstream.h`, `GenInfo.h`, `Operator.h`.
- LLVM support: `StringMap`, `StringSet`, `SmallVectorExtras`, command-line support, `formatv`, TableGen records and diagnostics.
- Python-side generated code depends on `_ods_common`, `_ods_cext`, `_ods_ir`, `_ods_ir.OpView`, `_ods_ir.OpAdaptor`, `_ods_ir.AttrBuilder`, and helper accessors such as `_ods_segmented_accessor` and `_ods_equally_sized_accessor`.

## Integration Points
- Registered mlir-tblgen action: `gen-python-op-bindings`.
- Shares op filtering/name safety concepts with `OpGenHelpers`.
- Consumes dialect-specific TableGen records for ops and optional Python type mapping records.
- Generated code is meant to live in MLIR Python dialect modules and register operations with `_ods_cext.register_operation(_Dialect)`.
- Enum attributes use dialect-qualified builder keys for `EnumAttr`-style attributes so they match registrations from the enum Python binding generator.

## Risks
- Generated Python API names depend on `sanitizeName`; collisions after sanitization are possible and are not globally de-duplicated in this file.
- Unsupported operand/result segment structures terminate generation with `PrintFatalError`.
- Attribute builder key selection must match Python-side registrations; mismatches leave raw attributes unconverted or fail at runtime.
- The builder assumes certain MLIR Python runtime helpers and generic constructor argument names; runtime API changes can break generated modules.
- `InferTypeOpInterface` inference is only considered when the op has no regions; ops outside that shape still require explicit result handling.
- `emitValueBuilder` parses previously formatted function argument strings, so changes to signature formatting can affect value-builder generation.

## Test/Build Signals
- Generator signal: `mlir-tblgen -gen-python-op-bindings -bind-dialect=<dialect>` should produce a syntactically valid Python module.
- Python import signal: generated modules should import with the MLIR Python runtime and register dialect/operations without traceback.
- Constructor tests should cover fixed, optional, variadic, attr-sized, same-sized variadic, successor, and variadic-region ops.
- Accessor tests should verify operand/result slicing and attribute getter/setter/deleter behavior, especially unit and optional attributes.
- Type hint/mapping tests should cover built-in and custom `PythonTypeName`/`PythonAttrType` records, including conflict diagnostics.

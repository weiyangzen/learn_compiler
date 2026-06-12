# Research: sources/llvm-project/mlir/python/mlir/dialects/ext.py

## Purpose
Implements a Python-side DSL for defining MLIR dialects, operations, dynamic types, and dynamic attributes using type annotations. It lowers annotations to IRDL constraints, emits an IRDL module, loads the dialect into the current context, registers dynamic casters and operation/adaptor classes, and provides a `Pure` trait bundle.

## Important APIs/Data Structures
Important APIs/data structures include `Dialect`, `Operation`, `OperationAdator`, `Type`, `Attribute`, `ConstraintLoweringContext`, `FieldSpecifier`, `FieldDef` and subclasses `OperandDef`, `ResultDef`, `AttributeDef`, `RegionDef`, `ParamDef`, field specifiers `result`, `infer_result`, `operand`, `attribute`, `infer_type_impl`, `partition_fields`, `normalize_value_range`, `match_optional`, and `Pure`.

## Control Flow
Subclass hooks collect annotated fields and traits, attach classes to a dialect, generate operation metadata, constructor signatures, properties, segment metadata, adaptors, and dynamic type/attribute accessors. Loading a dialect emits an IRDL module, runs `canonicalize, cse`, calls `irdl.load_dialects`, attaches traits, registers dialect/type/attribute/op casters with the native extension, and supports reload semantics. Constraint lowering recursively turns Python type hints, unions, type variables, MLIR dynamic types/attrs, and concrete type/attribute instances into IRDL constraint operations.

## Dependencies
Depends on Python typing/dataclasses/inspection utilities, generated `irdl` bindings, `_ods_common.segmented_accessor`, native `_mlir` extension APIs, `PassManager`, and MLIR dynamic dialect/type/attribute registration hooks.

## Integration Points
This file is an integration layer for Python-authored MLIR dialect experiments. It bridges Python annotations to IRDL definitions and runtime registration, and its generated operation/adaptor classes interoperate with normal `ir.OpView`, `ir.OpAdaptor`, interfaces, and native dialect lookup.

## Risks
Risks include heavy reliance on subclass metaprogramming, limited optional/variadic attribute and region support, possible context mismatch when reusing loaded dialects, Python type-hint edge cases, segment property correctness, and runtime failures if IRDL loading or canonicalization rejects generated definitions. The adaptor class name is spelled `OperationAdator`, so external code must use the actual exported name.

## Test/Build Signals
Build signals are pure-Python inclusion in core sources plus availability of IRDL bindings and the native extension registration APIs. Test signals should define a toy dialect with operands/results/attrs/regions, optional and variadic fields, dynamic types/attributes, inferred result types, `Pure` trait behavior, reload in a new context, and adaptor property access.

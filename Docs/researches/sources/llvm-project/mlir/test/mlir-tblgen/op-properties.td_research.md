# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-properties.td

## Purpose
This file tests generated C++ declarations and definitions for operation properties, including storage types, accessors, setters, builders, optional/default handling, property-backed attributes, and property hashing.

## Important APIs/Data Structures
It defines `OpWithAttr`, `DefaultI64Array`, `OpWithProps`, `OpWithSomeOptionalProperties`, and `OpWithOptionalPropsAndAttrs`. Important property kinds include `BoolProp`, `StringProp`, `ArrayProp<StringProp>`, `DefaultValuedProp<I32Prop>`, `OptionalProp<I64Prop>`, and an `IntArrayProp` subclass with custom defaults and storage override.

## Control Flow
The generator emits property adaptor base classes, typed property fields, getters/setters, builder overloads, and `computePropertiesHash`. FileCheck verifies optional builder parameters are only defaulted when safe, ambiguous optional attributes prevent premature defaults, string and array properties convert between storage and interface types, and attribute setters update `getProperties()`.

## Dependencies
The file includes `mlir/IR/AttrTypeBase.td`, `mlir/IR/EnumAttr.td`, `mlir/IR/OpBase.td`, and `mlir/IR/Properties.td`. It depends on generated op declarations/definitions and LLVM hashing utilities used in emitted code.

## Integration Points
The test protects the public C++ surface for operations that use properties rather than only attributes. It also bridges property-backed attributes with legacy attribute-like APIs exposed on generated operations.

## Risks
Builder signature checks are sensitive to ordering and default argument policy. Hashing checks are structural rather than semantic, so changes in hash-combine helper naming can affect the test without changing behavior.

## Test/Build Signals
The file is checked with `-gen-op-decls` under `DECL` and `-gen-op-defs` under `DEFS`. Passing means generated property declarations, definitions, builders, setters, and hashing all match expected output.

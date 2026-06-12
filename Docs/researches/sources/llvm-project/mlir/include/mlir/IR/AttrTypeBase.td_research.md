# Research: sources/llvm-project/mlir/include/mlir/IR/AttrTypeBase.td

## Purpose

`AttrTypeBase.td` defines the TableGen base classes used to describe MLIR attributes and types. It is the schema from which ODS/TableGen generates C++ attribute/type classes, storage, builders, accessors, parser/printer hooks, traits, and constraints.

## Important APIs/Data Structures

- Trait bases include `NativeAttrTrait`, `ParamNativeAttrTrait`, `GenInternalAttrTrait`, `PredAttrTrait`, and their type counterparts.
- Builder records include `AttrOrTypeBuilder`, `AttrBuilder`, `TypeBuilder`, and inferred-context variants.
- `AttrOrTypeDef` contains shared definition fields such as storage class/name, parameters, traits, mnemonic, assembly format, custom parser/printer flags, accessors, verifier generation, and extra declarations/definitions.
- `AttrDef`, `LocationAttrDef`, and `TypeDef` specialize definitions for attributes, locations, and types.
- Parameter records include `AttrOrTypeParameter`, `OptionalParameter`, `DefaultValuedParameter`, `StringRefParameter`, `APIntParameter`, `APFloatParameter`, `ArrayRefParameter`, self-allocation variants, and `AttributeSelfTypeParameter`.
- `ArrayOfAttr` defines a reusable array-valued attribute pattern.

## Control Flow

Dialect authors declare attributes and types by instantiating these TableGen classes. TableGen reads fields such as `parameters`, `builders`, `mnemonic`, `assemblyFormat`, and trait lists to generate C++ declarations, definitions, storage key handling, getters, optional `getChecked` methods, and parsing/printing support.

Parameter records control how values are stored, allocated into the storage allocator, compared for uniquing, parsed, printed, defaulted, and exposed through accessors. Builder records decide whether generated builders include an explicit `MLIRContext *` or infer context from parameters.

## Dependencies

The file includes common attribute/type constraints, generic constraints, dialect base definitions, and trait definitions. Its generated output is expected to interoperate with MLIR storage uniquers, parser/printer infrastructure, and dialect registration.

## Integration Points

This is a foundational ODS contract used by dialect `.td` files throughout MLIR. It connects declarative dialect definitions to generated C++ wrappers, storage classes, attribute/type constraints, custom assembly formats, and operation attribute/type parameter handling.

## Risks

String-valued C++ snippets are emitted verbatim, so invalid types, parser snippets, comparators, or allocators fail at generated C++ compile time. Parameter default values affect optional parsing and printing elision. Incorrect allocation or comparator code can break uniquing or leave dangling references in storage.

## Test/Build Signals

Signals include TableGen generation for dialect attr/type definitions, generated C++ compilation, parser/printer round trips for mnemonic and custom assembly formats, storage uniquing tests for parameters requiring allocation, and verifier/getChecked generation tests.

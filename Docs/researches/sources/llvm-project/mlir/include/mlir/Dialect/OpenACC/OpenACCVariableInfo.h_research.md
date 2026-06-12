# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCVariableInfo.h

## Purpose
`OpenACCVariableInfo.h` defines the base C++ attribute class and trait used for language-specific variable metadata carried through OpenACC recipe generation. It allows source dialects to attach metadata without forcing the OpenACC dialect to know every language-specific attribute class.

## Important APIs/Data Structures
- `AttributeTrait::IsVariableInfo` is a trait that dialect-specific attributes can attach.
- `VariableInfoAttr` derives from `mlir::Attribute` and defines `classof` by checking for `IsVariableInfo`.

## Control Flow
There is no runtime transformation logic in this header. The type-erased `VariableInfoAttr` value flows through type-interface methods such as `genPrivateVariableInfo`, `generatePrivateInit`, `generateCopy`, and `generatePrivateDestroy`.

## Dependencies
The header includes `mlir/IR/Attributes.h` and uses MLIR attribute trait infrastructure. It is referenced by `OpenACCTypeInterfaces.td` method signatures.

## Integration Points
Source dialects can define attributes with `IsVariableInfo` and return them from `MappableTypeInterface::genPrivateVariableInfo`. OpenACC recipe helpers then pass the metadata back into interface hooks for allocation, copy, combiner, or destruction decisions.

## Risks
The base class only checks for a trait, so semantic correctness depends on implementers attaching the trait to valid metadata attributes. Consumers must dyn_cast to the expected language-specific subclass and handle absence or mismatches. Metadata lifetime is tied to MLIR attributes, so it should be immutable and context-owned.

## Test/Build Signals
Compilation verifies the trait and classof helper. Tests should create a dialect-specific variable-info attribute, confirm it casts to `VariableInfoAttr`, and verify recipe-generation hooks receive and interpret it correctly.

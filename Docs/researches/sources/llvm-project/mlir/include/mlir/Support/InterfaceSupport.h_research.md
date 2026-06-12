# Research: sources/llvm-project/mlir/include/mlir/Support/InterfaceSupport.h

## Purpose
This header implements the low-level support for MLIR's concept-based interfaces on operations, attributes, types, and dialect-like objects.

## Important APIs/Data Structures
`detail::Interface` is a CRTP base storing a value and a pointer to an interface concept implementation. Its nested `Trait` registers an interface with a concrete object. `InterfaceMap` maps `TypeID` values to allocated concept models, with helpers to build maps from trait lists and insert external models.

## Control Flow
Generated or handwritten interface traits provide concept and model classes. Objects register models into an `InterfaceMap`. Constructing a concrete interface looks up the concept pointer for a value and asserts that the value implements it. Calls on the concrete interface dispatch through the concept pointer.

## Dependencies
It depends on `TypeID`, LLVM arrays, dense maps, type-name support, detection idioms, and MLIR/LLVM casting utilities.

## Integration Points
This underpins op interfaces, attr/type interfaces, dialect interfaces, fallback models, and generated interface code from TableGen.

## Risks
Concept models are placement-new allocated with `malloc` and freed manually, so destructor assumptions matter. Interface maps are sorted by `TypeID`; insertion and lookup invariants must hold. The framework assumes model classes carry no non-static data unless carefully handled.

## Test/Build Signals
Tests should register multiple interfaces, look them up by type, exercise external/fallback models, verify `classof`, and run under sanitizers to catch allocation or destruction mistakes.

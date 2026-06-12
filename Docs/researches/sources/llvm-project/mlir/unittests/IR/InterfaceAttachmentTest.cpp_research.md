# Research: sources/llvm-project/mlir/unittests/IR/InterfaceAttachmentTest.cpp

## Purpose
This file tests attaching external interfaces to types, attributes, and operations without declaring them directly on the concrete class.

## Important APIs/Data Structures
It defines external interface models for builtin and test dialect types/attributes/ops using `ExternalModel` and `FallbackModel`. APIs include `attachInterface`, `DialectRegistry::addExtension`, `appendDialectRegistry`, `isa/dyn_cast` interface queries, and promised-interface declarations.

## Control Flow
Tests first assert interfaces are absent, attach or register models, then verify instance and static methods, default-method overrides, delayed registration during context construction or append, builtin delayed registration, fallback models, repeated registration, operation interface attachment, and promised interface behavior.

## Dependencies
Dependencies include builtin attributes/types/ops, test dialect attributes/types/ops, owning op refs, and gtest.

## Integration Points
The tests validate MLIR’s extensibility model for adding interfaces to existing IR classes through contexts and dialect registries.

## Risks
Many checks depend on generated test dialect interfaces. Interface availability is context-local, so tests must avoid cross-context assumptions except where explicitly asserted.

## Test/Build Signals
Passing tests signal that external interfaces attach correctly to builtin and non-builtin IR entities, delayed registry extensions affect loaded objects, fallback models compile and dispatch, repeated registration is safe, and promised-interface queries work.

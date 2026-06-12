# Research: sources/llvm-project/mlir/unittests/IR/OpPropertiesTest.cpp

## Purpose
This file tests operation property support, including parsing/printing, mutation, diagnostics, defaults, cloning, equivalence hashing, `OperationState` property creation, and discardable attributes for operations without properties.

## Important APIs/Data Structures
Local `TestProperties` contains scalar, vector, and shared pointer fields. Conversion hooks `setPropertiesFromAttribute`, `getPropertiesAsAttribute`, and `computeHash` define property parsing, printing, and hashing. `OpWithProperties` declares `using Properties = TestProperties`; `OpWithoutProperties` declares inherent attribute names without properties.

## Control Flow
Tests parse generic operations with property dictionaries, print them, mutate properties in place, test invalid property diagnostics, create ops with default properties, clone operations, compare operation-equivalence hashes as fields change, populate properties through `OperationState::getOrAddProperties`, and validate discardable/inherent attribute handling for an op without properties.

## Dependencies
Dependencies include MLIR attributes, op definition/support, parser, and gtest.

## Integration Points
The file validates the bridge between operation storage properties and generic assembly, diagnostics, cloning, hashing, and attribute classification.

## Risks
The local hooks are part of the test operation contract; changing property serialization or hashing semantics affects many assertions. Floating-point hashing uses raw bytes and assumes stable representation for the test values.

## Test/Build Signals
Passing tests signal that operation properties round-trip through generic syntax, expose mutable storage, report malformed dictionaries, preserve defaults and clone state, affect equivalence hashes, and coexist with discardable attrs.

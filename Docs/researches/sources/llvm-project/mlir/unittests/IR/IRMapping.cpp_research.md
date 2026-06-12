# Research: sources/llvm-project/mlir/unittests/IR/IRMapping.cpp

## Purpose
This file tests `IRMapping` lookup behavior for typed values and mapping population during operation cloning.

## Important APIs/Data Structures
The main APIs are `IRMapping::map`, `lookup`, `lookupOrNull`, `Operation::clone`, `TypedValue<IntegerType>`, `OperationState`, `Region`, and `OwningOpRef`.

## Control Flow
The typed-value test creates test dialect constants of different types, maps an i64 value to an f64 value, casts the source to `TypedValue<IntegerType>`, and verifies lookup. The clone test creates an owner operation containing a no-result nested op, clones it with an `IRMapping`, and verifies both owner and nested operation mappings.

## Dependencies
Dependencies include IR mapping, builders, gtest, and generated test dialect ops.

## Integration Points
The file validates mapping behavior used by cloning, rewriting, and transformations that track old-to-new values or operations.

## Risks
The clone test uses unregistered operation names and manual ownership; incorrect destruction or region setup would invalidate the test. It only covers operation mapping, not block or region mappings.

## Test/Build Signals
Passing tests signal that typed value keys work in `IRMapping` and that cloning records operation mappings for both top-level and nested operations.

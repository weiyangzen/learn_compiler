# Research: sources/llvm-project/orc-rt/unittests/RTTITest.cpp

## Purpose
Tests ORC-RT lightweight RTTI base/derived class identification.

## Important APIs and Data Structures
Uses `RTTI.h`, `RTTIExtends`, `RTTIRoot`, and sample `MyBase`, `MyDerivedA`, and `MyDerivedB` classes.

## Control Flow
The test creates base/derived relationships and verifies `classof`/type checks distinguish base membership and sibling derived types.

## Dependencies
Depends on `RTTI.h` and GoogleTest.

## Integration Points
Protects custom RTTI used by task types and other polymorphic runtime objects without relying entirely on C++ RTTI.

## Risks
Risks include incorrect class ID inheritance, sibling type confusion, and linker issues with root IDs.

## Test and Build Signals
Signals are passing `ExtensibleRTTITest.BaseCheck` and successful link of `RTTI.cpp`.

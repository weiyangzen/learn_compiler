# Research: sources/llvm-project/orc-rt/lib/executor/RTTI.cpp

## Purpose
Provides out-of-line anchors for ORC-RT's lightweight RTTI root type.

## Important APIs and Data Structures
Defines `RTTIRoot::ID` and `RTTIRoot::anchor()`.

## Control Flow
The translation unit gives the RTTI root a stable addressable ID and virtual anchor so derived `RTTIExtends` classes can compare class IDs.

## Dependencies
Depends on `RTTI.h` only.

## Integration Points
Integrated by `Task`/`GenericTask` and other ORC-RT polymorphic types that use the custom RTTI hierarchy.

## Risks
Risks are low, but removing the out-of-line ID/anchor can break type identity or cause linker errors.

## Test and Build Signals
Signals are successful executor linking and RTTITest checks for base/derived `classof` behavior.

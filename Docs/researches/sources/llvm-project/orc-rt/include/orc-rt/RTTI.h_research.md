# Research: sources/llvm-project/orc-rt/include/orc-rt/RTTI.h

## Purpose
Provides an extensible RTTI system independent of compiler RTTI.

## Important APIs/Data Structures
Defines `RTTIRoot`, `RTTIExtends<ThisT, ParentT>`, static class IDs, `dynamicClassID`, `isA`, `classof`, and free `isa<To>(From)`.

## Control Flow
Derived classes use CRTP to install a unique static ID and delegate base checks to the parent. `isa` calls the target class's `classof`.

## Dependencies
Depends on `<type_traits>` and forward-declared `ErrorInfoBase`.

## Integration Points
Used by `Error.h` as the foundation for dynamic error type checks. Non-error custom hierarchies can use `RTTIExtends`; error types must use `ErrorExtends`.

## Risks
Only single RTTI parent inheritance is supported. The `RTTIRoot::anchor` and static ID definitions require implementation/linkage support elsewhere. Typo in comments says `RTTIExtents`.

## Test/Build Signals
Compile/link tests should instantiate root and derived classes and verify `isa` behavior across parent and sibling classes.

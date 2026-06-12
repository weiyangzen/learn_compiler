# Research: sources/llvm-project/mlir/include/mlir/TableGen/Interfaces.h

## Purpose
This header declares TableGen wrappers for MLIR interface definitions and interface methods.

## Important APIs/Data Structures
`InterfaceMethod` exposes return type, method name, unique overload name, static/pure-virtual/declaration flags, optional body, default implementation, description, and arguments. `Interface` exposes name, fully qualified name, C++ namespace, methods, description, extra declarations for interface/trait/shared code, extra `classof`, verify body, base interfaces, and region-aware verification. Specialized wrappers are `AttrInterface`, `OpInterface`, `TypeInterface`, and `DialectInterface`.

## Control Flow
Interface generators construct an `Interface` from a record, collect methods and base interfaces, then emit concept, model, trait, external model, declaration, verification, and documentation code.

## Dependencies
It depends on `LLVM.h`, LLVM small vectors, string maps, strings, iterators, and TableGen record/init classes.

## Integration Points
It feeds generation for operation, attribute, type, and dialect interfaces, which at runtime use the support layer in `InterfaceSupport.h`.

## Risks
Overloaded methods require stable unique names. Base interfaces are deep-copied and must not recursively explode. Extra code snippets can introduce invalid or inconsistent generated C++.

## Test/Build Signals
Tests should generate interfaces with overloaded methods, static methods, pure virtual methods, default implementations, base interfaces, verify hooks with and without regions, and each specialized interface kind.

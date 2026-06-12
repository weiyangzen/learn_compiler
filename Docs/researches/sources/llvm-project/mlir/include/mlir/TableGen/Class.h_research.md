# Research: sources/llvm-project/mlir/include/mlir/TableGen/Class.h

## Purpose
This header provides helper classes for MLIR TableGen backends that emit split C++ class declarations and definitions.

## Important APIs/Data Structures
It models `MethodParameter`, `MethodParameters`, `MethodSignature`, `MethodBody`, abstract `ClassDeclaration`, `Method`, `Constructor`, `ParentClass`, `UsingDeclaration`, `Field`, `VisibilityDeclaration`, `ExtraClassDeclaration`, and `Class`. `Method::Properties` tracks static, constructor, private, declaration, inline, constexpr, and const qualifiers. `Class` owns pending methods, fields, parents, declarations, and template parameters.

## Control Flow
Generators construct a `Class`, add parents, methods, constructors, fields, using declarations, and extra snippets, then call `finalize`. Finalization organizes public methods, private methods, and fields into declarations with visibility markers. `writeDeclTo` emits declarations and inline definitions; `writeDefTo` emits out-of-line definitions.

## Dependencies
It depends on `IndentedOstream`, `LLVM.h`, `CodeGenHelpers.h`, and LLVM string/set/vector utilities.

## Integration Points
Op, attr/type, interface, and dialect generators use these classes to avoid ad hoc C++ string emission.

## Risks
Method redundancy pruning depends on signature subsumption and default parameters. Template classes force inline methods. Raw extra declarations/definitions must be reindented correctly and can still contain invalid C++.

## Test/Build Signals
Tests should emit classes with inheritance, template parameters, constructors with member initializers, overloaded methods, private methods, fields, using declarations, extra snippets, and separate declaration/definition files.

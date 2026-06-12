# Research: sources/llvm-project/mlir/lib/TableGen/Interfaces.cpp

## Purpose
This file implements TableGen wrappers for MLIR interfaces and interface methods. It normalizes method signatures, arguments, descriptions, default implementations, verification hooks, and interface class categories for op, attr, type, and dialect interfaces.

## Important APIs/data structures
`InterfaceMethod` wraps a method record and stores parsed `Argument` entries plus a unique name. It exposes return type, method name, static/pure/declaration flags, body, default implementation, description, and argument list.

`Interface` wraps an interface record, builds a vector of `InterfaceMethod`, and exposes name, fully qualified name, namespace, description, extra class/trait/shared declarations, extra `classof`, verify hook, region-aware verification flag, and subclass classifiers. `AttrInterface`, `OpInterface`, `TypeInterface`, and `DialectInterface` implement `classof()`.

## Control Flow
`InterfaceMethod` construction reads the TableGen argument DAG/list and converts entries into method arguments. `Interface` construction reads the method list, detects duplicate method names, and creates stable unique method names where needed. Getter methods then expose fields directly. Classifier functions test TableGen superclass membership.

## Dependencies
The implementation depends on `mlir/TableGen/Interfaces.h`, LLVM ADT utilities, `Twine`, TableGen `Record`/`DagInit`/`ListInit`, and TableGen error reporting.

## Integration Points
Interface generators use these wrappers to emit C++ interface declarations, concepts, traits, external models, fallback verification, and method forwarding. `Trait.cpp` also wraps interface traits by constructing `Interface` objects from trait records.

## Risks
Method uniqueness and argument parsing are coupled to TableGen schema details. Duplicate or overloaded method definitions can create generated-name instability if not handled consistently. Optional code fragments are emitted as raw C++ and validated only by generated-code compilation.

## Test/build signals
Interface TableGen tests and compilation of generated interface headers/source are key signals. Failures may show up as duplicate generated method names, missing default implementations, or broken verifier hooks.

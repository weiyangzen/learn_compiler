# Research: sources/llvm-project/mlir/tools/mlir-tblgen/TosaUtilsGen.cpp

## Purpose
`TosaUtilsGen.cpp` generates TOSA operation availability implementation methods. It is a smaller counterpart to the SPIR-V availability generator and focuses on emitting utility definitions for records derived from `Tosa_Op`.

## Important APIs/Data Structures
The local `Availability` wrapper reads TableGen `Availability` records and exposes the direct availability class, query function name and return type, merge action, initializer, instance preparation, and instance expression. `getAvailabilities` extracts an operation's `availability` list. `Operator` provides C++ class names and operation metadata.

## Control Flow
`emitAvailabilityImpl(const Operator &, raw_ostream &)` collects all availability records on one op, groups them by direct availability class, emits one query method per class on the op C++ class, initializes an overall requirement value, and applies each matching availability instance through `tgfmt` substitutions. The record-level overload writes a source header, iterates all `Tosa_Op` definitions, and only emits methods when `autogenAvailability` is set. The backend is registered as `gen-tosa-avail-impls`.

## Dependencies
The file depends on MLIR TableGen attribute, enum, operator, formatting, codegen helper, and generator registration headers plus LLVM TableGen and formatting utilities. Generated code depends on the availability interface declarations and TOSA op C++ classes.

## Integration Points
The generator is selected through `mlir-tblgen -gen-tosa-avail-impls`. Generated definitions are expected to be compiled into TOSA dialect support code that implements availability queries declared elsewhere.

## Risks
Availability records must have one direct superclass or generation fails. The merge snippets are emitted as C++ and rely on the `$overall` and `$instance` substitutions matching the TableGen contract. If an op has availability entries but `autogenAvailability` is false, no implementation is emitted.

## Test/Build Signals
Build success of generated TOSA availability implementation files is the primary signal. Dialect-level tests that query availability on TOSA operations can catch incorrect merge actions, missing generated methods, or malformed TableGen snippets.

# Research: sources/llvm-project/mlir/examples/standalone/lib/Standalone/StandaloneTypes.cpp

## Purpose
Materializes generated standalone type definitions and registers them with the dialect.

## Important APIs/Data Structures
Generated `StandaloneOpsTypes.cpp.inc`, `StandaloneDialect::registerTypes`, and generated `GET_TYPEDEF_LIST`.

## Control Flow
The file includes generated type class definitions, then `registerTypes` adds every generated type to the dialect.

## Dependencies
Depends on standalone type/dialect headers, MLIR builders/dialect implementation, LLVM TypeSwitch, and generated type include output.

## Integration Points
Called from `StandaloneDialect::initialize`; C API and Python bindings depend on `CustomType` being registered.

## Risks
Generated type list and class definitions must match the `.td` definitions. Missing registration breaks parsing of custom type syntax.

## Test/Build Signals
Successful creation and parsing of `!standalone.custom<...>` in C++/C/Python tests.

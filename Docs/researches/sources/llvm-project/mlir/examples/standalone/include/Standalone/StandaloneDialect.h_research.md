# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneDialect.h

## Purpose
Declares the generated C++ standalone dialect class interface.

## Important APIs/Data Structures
Includes `mlir/IR/Dialect.h`, `mlir/Bytecode/BytecodeOpInterface.h`, and generated `Standalone/StandaloneOpsDialect.h.inc`.

## Control Flow
The file is a thin include wrapper: tablegen emits the actual dialect class declaration, and C++ users include this stable header.

## Dependencies
Depends on generated tablegen output from `StandaloneDialect.td` through `add_mlir_dialect`.

## Integration Points
Included by dialect implementation, passes, tools, plugin, C API, and Python extension code that need `mlir::standalone::StandaloneDialect`.

## Risks
Generated include availability depends on CMake target ordering. Header changes are mostly driven by `.td` changes rather than manual C++ declarations.

## Test/Build Signals
Successful compile of users including the generated dialect header.

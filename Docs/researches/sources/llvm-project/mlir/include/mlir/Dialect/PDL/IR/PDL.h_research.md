# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDL.h

## Purpose
Public C++ dialect header for the Pattern Descriptor Language dialect.

## Important APIs/Data Structures
Includes `mlir/IR/Dialect.h` and the generated `PDLOpsDialect.h.inc`, which declares the PDL dialect class.

## Control Flow
There is no runtime control flow. The header provides include-guarded access to generated dialect declarations.

## Dependencies
Depends on MLIR's core `Dialect` base class and TableGen output produced from the PDL dialect definitions.

## Integration Points
Consumers include this file to register or reference the PDL dialect. `PDLInterp.h` includes it because the interpreter dialect depends on PDL.

## Risks
The wrapper is thin, so risks are primarily generated-file availability and include ordering. If the dialect class generation changes, this header is the stable include path most clients will hit.

## Test/Build Signals
Successful compilation of code that includes `PDL.h` and registers `pdl::PDLDialect` is the main signal. Dialect loading tests also cover this wrapper indirectly.

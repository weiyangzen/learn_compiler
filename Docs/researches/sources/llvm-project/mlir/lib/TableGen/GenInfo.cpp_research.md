# Research: sources/llvm-project/mlir/lib/TableGen/GenInfo.cpp

## Purpose
This file implements registration and command-line listing support for MLIR TableGen generators. It lets individual generator translation units register themselves under command-line names.

## Important APIs/data structures
`GenInfo` objects are stored in a process-global `llvm::ManagedStatic<std::vector<GenInfo>> generatorRegistry`. `GenRegistration` appends generator descriptors to that registry. `GenNameParser` integrates the registry with LLVM command-line option parsing and help output.

## Control Flow
Creating a `GenRegistration` with an argument name, description, and generator function pushes a `GenInfo` into the registry. `GenNameParser` forwards the registry range to its base parser. `printOptionInfo()` prints generator command-line help by delegating to the parser machinery.

## Dependencies
The file depends on `mlir/TableGen/GenInfo.h`, `mlir/TableGen/GenNameParser.h`, LLVM command-line support, and `ManagedStatic` lifetime management.

## Integration Points
MLIR TableGen backends register through this mechanism so `mlir-tblgen` can offer generator choices. It is part of the executable’s plugin-like static registration model.

## Risks
Registration order follows static initialization across linked objects, so help ordering may depend on link composition. Missing static initializers mean generators silently do not appear. The global registry is process-wide and assumes normal single-process TableGen execution.

## Test/build signals
Builds of `mlir-tblgen` and command-line tests listing generator options validate this code. A missing generator entry in `mlir-tblgen --help` is a practical failure signal.

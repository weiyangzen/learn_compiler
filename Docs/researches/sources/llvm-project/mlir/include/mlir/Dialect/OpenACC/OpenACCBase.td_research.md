# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCBase.td

## Purpose
Defines the base OpenACC dialect declaration for TableGen.

## Important APIs/data structures
`OpenACC_Dialect` names the dialect `acc`, uses default attribute and type printer/parser support, sets C++ namespace `::mlir::acc`, and declares dependent dialects MemRef, LLVM, and GPU.

## Control flow
This is declarative dialect metadata. Generated dialect code uses these properties for registration, parsing, printing, and dependency loading.

## Dependencies
Includes `mlir/IR/AttrTypeBase.td` and names dependent dialects by C++ namespace-qualified identifiers.

## Integration points
Other OpenACC TableGen files include this base dialect definition. The generated dialect is included from `OpenACC.h` and loaded by OpenACC pipelines.

## Risks
Dependent dialects must match operations and types referenced by OpenACC lowering and generated ops. Changing dialect name or namespace would be a broad IR compatibility break.

## Test/build signals
Dialect TableGen generation, dialect registration, and parser/printer tests for `acc` operations and attributes are key signals.

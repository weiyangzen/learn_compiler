# Research: sources/llvm-project/mlir/include/mlir/Interfaces/RuntimeVerifiableOpInterface.h

## Purpose
This header exposes the generated C++ declarations for `RuntimeVerifiableOpInterface`. It is the include surface for operations that can emit runtime verification IR.

## Important APIs/Data Structures
No custom declarations are added directly. The header includes `mlir/IR/OpDefinition.h` and generated `mlir/Interfaces/RuntimeVerifiableOpInterface.h.inc`.

## Control Flow
Consumers include this header, query the generated operation interface, and invoke the op-specific runtime verification method declared by generated code.

## Dependencies
The header depends on MLIR operation definitions and generated interface output from `RuntimeVerifiableOpInterface.td`.

## Integration Points
Runtime verification passes and dialect operations use this header to generate checks for dynamic conditions that static verifiers cannot prove.

## Risks
The behavior is entirely generated and implemented by concrete ops; this header alone does not enforce correct abort/check construction. Missing generated include output breaks compilation.

## Test/Build Signals
Build tests should compile an implementation and use of the interface. Behavioral tests should run a pass that calls the generated interface and inspect emitted runtime checks.

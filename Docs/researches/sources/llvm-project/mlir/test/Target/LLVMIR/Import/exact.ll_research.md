# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/exact.ll

## Purpose
This test verifies import of the LLVM `exact` flag on division and shift operations.

## Important APIs/Data Structures
It uses integer operations such as exact signed/unsigned division or exact shift-right and expects MLIR LLVM dialect operations to preserve the `exact` attribute.

## Control Flow
The IR is straight-line computation, keeping the check focused on operation flag translation.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, and LLVM dialect operation attributes for exact arithmetic semantics.

## Integration Points
The exact flag informs later simplification and code generation by stating that no remainder or discarded bits exist. Import preservation keeps LLVM optimization assumptions available in MLIR.

## Risks
Dropping `exact` loses optimization potential; inventing it where absent would be incorrect. Printer spelling drift is also a FileCheck risk.

## Test/Build Signals
FileCheck matching of `exact` on imported operations is the validation signal.

# Research: sources/llvm-project/mlir/test/mlir-pdll/Parser/include/interfaces.td

## Purpose
Defines interface symbols used by PDLL parser include tests.

## Important APIs/Data Structures
Declares `TestAttrInterface`, `TestOpInterface`, and `TestTypeInterface`.
Local definitions observed: `TestAttrInterface`; `TestOpInterface`; `TestTypeInterface`.

## Control Flow
Parser tests include this file before op fixtures so constraints can reference the interfaces.

## Dependencies
Depends on `mlir/IR/OpBase.td`.

## Integration Points
Consumed by `Parser/include/ops.td` and excluded from direct lit execution.

## Risks
Interface namespace or name changes ripple into parser tests.

## Test/Build Signals
PDLL parser diagnostics should be able to resolve all three test interfaces.

Source length: 5 lines.

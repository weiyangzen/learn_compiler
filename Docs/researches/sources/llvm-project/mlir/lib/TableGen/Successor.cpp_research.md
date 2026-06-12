# Research: sources/llvm-project/mlir/lib/TableGen/Successor.cpp

## Purpose
This file implements the small `Successor` wrapper query used by MLIR operation TableGen support. It identifies whether an operation successor constraint is variadic.

## Important APIs/data structures
`Successor` wraps a TableGen successor constraint record as declared in `Successor.h`. The implemented API is `Successor::isVariadic()`, which checks for the `VariadicSuccessor` superclass.

## Control Flow
The control flow is direct: `isVariadic()` queries `def->isSubClassOf("VariadicSuccessor")` and returns the Boolean result.

## Dependencies
The file depends on `mlir/TableGen/Successor.h` and LLVM TableGen `Record` APIs.

## Integration Points
`Operator.cpp` uses `Successor::isVariadic()` while parsing an op's `successors` DAG, enforcing that only the last successor can be variadic. `CodeGenHelpers.cpp` collects successor constraints for static verifier function generation.

## Risks
The wrapper assumes a valid TableGen record and a stable superclass name. Any new successor cardinality concept would need matching wrapper updates.

## Test/build signals
Operation TableGen tests for branch-like ops and variadic successors validate this behavior indirectly. Failures appear as TableGen fatal errors or generated successor accessor/verifier changes.

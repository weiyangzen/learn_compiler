# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/TransformOps/DLTITransformOps.td

## Purpose
Defines Transform dialect operations that interact with DLTI metadata.

## Important APIs/Data Structures
The main op is `QueryOp`, spelled `transform.dlti.query`, with transform interfaces, memory effects, key operands/attributes, and payload handle/result typing defined in TableGen.

## Control Flow
TableGen generates the op class and verifier/assembly glue. At runtime, the op reads a payload handle, queries DLTI attributes by key sequence, and returns transform values representing query results.

## Dependencies
Depends on DLTI definitions, Transform dialect op/type definitions, transform interfaces, and side-effect interfaces.

## Integration Points
Integrated through `DLTITransformOps.h` and the DLTI transform dialect extension registration path.

## Risks
Query keys and result typing must stay aligned with `dlti::query`. Transform failure mode matters because missing DLTI metadata may be a silenceable transform failure rather than a hard crash.

## Test/Build Signals
Build signals are generated `DLTITransformOps.*.inc`. Tests should parse `transform.dlti.query`, execute it on operations with nested DLTI maps, and check failure behavior for absent keys.

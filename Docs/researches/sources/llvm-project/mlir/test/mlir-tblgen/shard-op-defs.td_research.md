# Research: sources/llvm-project/mlir/test/mlir-tblgen/shard-op-defs.td

## Purpose
This small test verifies operation declaration and definition sharding with `-op-shard-count=2`.

## Important APIs/Data Structures
It defines `Test_Dialect` with C++ namespace `test`, a `Test_Op` base class, and three operations: `OpA`, `OpB`, and `OpC`. The generated artifacts of interest are sharded registration functions and `GET_OP_DEFS_*` sections.

## Control Flow
`mlir-tblgen` partitions generated op definitions into two shards. FileCheck expects declarations for all ops and registration entry points, then verifies shard 0 contains `OpAAdaptor` and `OpBAdaptor` while shard 1 contains `OpCAdaptor`.

## Dependencies
The file includes `mlir/IR/OpBase.td` and depends on the op declaration/definition generators' sharding support.

## Integration Points
This test protects build scalability support for large dialects that split generated op definitions across multiple compilation units.

## Risks
Shard assignment is deterministic and therefore can be sensitive to generator ordering changes. The behavioral risk is missing or duplicate registration across shards.

## Test/Build Signals
The run lines use `-gen-op-defs -op-shard-count=2` and `-gen-op-decls -op-shard-count=2`. Passing means sharded definitions and registration helpers are emitted consistently.

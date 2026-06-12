# Research: sources/llvm-project/mlir/lib/Conversion/ShardToMPI/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRShardToMPI` conversion library, which lowers Shard dialect communication operations to MPI dialect operations and supporting standard dialect code.

## Important APIs/data structures
The target contains `ShardToMPI.cpp`, adds the public conversion header directory, and depends on generated pass declarations through `MLIRConversionPassIncGen`.

## Control Flow
CMake registers the conversion library, declares generated dependencies, links LLVM Core, and links all MLIR dialect libraries needed by the conversion patterns.

## Dependencies
Linked libraries include DLTIDialect, Func, IR, Linalg transforms, Affine, Arith, ControlFlow, SCF, Tensor, MemRef, Pass, Shard, MPI, and Transforms.

## Integration Points
The target provides the Shard-to-MPI pass implementation for MLIR tools and conversion pipelines that need distributed tensor communication lowered to MPI primitives.

## Risks
The C++ source uses many dialects and transformation helpers; missing any linked dialect can produce unresolved symbols or pass registration failures. The dependency list must stay aligned with patterns emitted by `ShardToMPI.cpp`.

## Test/build signals
Successful build validates the broad dialect link set. Runtime tests should instantiate the pass and cover allreduce, allgather, reduce-scatter, halo update, sharding metadata, and process index lowerings.

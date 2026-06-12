# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVNonUniformOps.td

## Purpose

This TableGen file defines SPIR-V non-uniform group operations from section 3.32.24 of the SPIR-V specification. These operations exchange, reduce, vote on, or query values across workgroup/subgroup invocations.

## Important APIs/Data Structures

- `SPIRV_GroupNonUniformArithmeticOp` is a reusable base class for arithmetic reductions/scans. It adds execution scope restrictions, `SPIRV_GroupOperationAttr`, a scalar/vector value, optional cluster size, and a matching result type.
- Ballot operations include `GroupNonUniformBallot`, `BallotFindLSB`, `BallotFindMSB`, and `BallotBitCount`, using vector-of-four 32-bit integer ballot masks and unsigned integer results.
- Broadcast and shuffle operations include `Broadcast`, `BroadcastFirst`, `Shuffle`, `ShuffleDown`, `ShuffleUp`, `ShuffleXor`, `RotateKHR`, and `QuadSwap`.
- Arithmetic ops include floating-point add/min/max/mul and integer add/mul/signed min/max/unsigned min/max.
- Bitwise/logical ops include bitwise and/or/xor and logical and/or/xor variants.
- Vote ops include `All`, `Any`, and `AllEqual`, returning boolean results.
- Most ops encode execution scope constraints with `SPIRV_ExecutionScopeAttrIs`, commonly limiting scope to `Subgroup` or allowing `Workgroup` and `Subgroup`.

## Control Flow

The operations do not contain MLIR regions or branches. Their semantics depend on dynamic instances executed by multiple invocations within the selected execution scope. Some descriptions require convergence-like behavior, dynamic uniformity, or all invocations in a scope-restricted tangle reaching the same operation instance before progress.

## Dependencies

This file relies on SPIR-V base definitions already in scope from the aggregate include chain, including `SPIRV_Op`, scope and group-operation attributes, scalar/vector constraints, integer/float/bool constraints, capabilities, extensions, and version definitions. It is included by `SPIRVOps.td`.

## Integration Points

Non-uniform ops integrate with GPU/SPIR-V lowering paths for subgroup and workgroup collectives. They also interact with availability checking because individual ops require capabilities such as `GroupNonUniform`, `GroupNonUniformArithmetic`, `GroupNonUniformBallot`, `GroupNonUniformShuffle`, `GroupNonUniformVote`, `GroupNonUniformQuad`, `GroupNonUniformRotateKHR`, and NV partitioned capabilities. The generated assembly formats expose SPIR-V scope and operation attributes directly in textual MLIR.

## Risks

- Many operations set `hasVerifier = 0`, so nuanced SPIR-V rules such as constant-only cluster sizes, supported group operations, and lane/direction restrictions may rely on separate verifiers or downstream validation.
- Execution scope restrictions differ by operation; using `Workgroup` where only `Subgroup` is legal can produce invalid SPIR-V.
- Optional cluster size semantics require power-of-two and range constraints that are documented but not always encoded in operand type constraints.
- Non-uniform control flow can make otherwise well-typed IR semantically undefined.

## Test/Build Signals

Testing should cover parser/printer formats for scope, group operation, optional cluster size, and direction attributes. Verifier/availability tests should exercise each capability family and illegal scopes. Build signals primarily come from TableGen generation of the large op set and C++ compilation of generated declarations.

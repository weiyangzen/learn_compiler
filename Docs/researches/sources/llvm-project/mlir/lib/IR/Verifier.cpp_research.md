# Research: sources/llvm-project/mlir/lib/IR/Verifier.cpp

## Purpose
This file implements MLIR's operation verifier entry point. It checks structural IR validity, operation and dialect invariants, region/block constraints, MLIRContext consistency, and SSA dominance.

## Important APIs/data structures
`mlir::verify(Operation *, bool)` constructs `OperationVerifier`. Internal APIs include `verifyOpAndDominance`, `verifyOperation`, `verifyDominanceOfContainedRegions`, entrance/exit visitors for blocks and operations, and `diagnoseInvalidOperandDominance`. Worklist entries are `PointerUnion<Operation *, Block *>` plus an entry/exit bit.

## Control Flow
Verification first checks operation structure and registered invariants, then builds dominance information only after the IR is structurally safe enough. The structural pass uses an explicit DFS with entrance and exit phases. Isolated-from-above nested operations are collected and recursively verified in parallel. Dominance checking walks contained regions and verifies each reachable operand use.

## Dependencies
It depends on core IR, dialect verification hooks, `DominanceInfo`, `RegionKindInterface`, MLIR threading utilities, diagnostics, and LLVM pointer utilities.

## Integration Points
Every dialect and transformation relies on this file when calling `verify`. Registered operations participate through `verifyInvariants` and `verifyRegionInvariants`; dialects participate through attribute and unknown-operation policies.

## Risks
Verifier order is deliberate: dominance construction can crash on malformed CFGs, so structural checks must remain first. Context mismatch diagnostics avoid using the wrong diagnostic handler. Parallel isolated-region verification must not mutate IR.

## Test/build signals
Signals include MLIR verifier tests for malformed blocks, region kind constraints, dominance failures, unregistered dialect behavior, and cross-context misuse. Build target is `MLIRIR`.

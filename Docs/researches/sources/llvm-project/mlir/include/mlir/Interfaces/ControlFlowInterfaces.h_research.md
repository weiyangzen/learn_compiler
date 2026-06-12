# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ControlFlowInterfaces.h

## Purpose
Declares handwritten support types and utilities for MLIR control-flow operation interfaces, then includes generated interface declarations.

## Important APIs and Data Structures
`SuccessorOperands` models produced and forwarded operands to branch successors. `RegionSuccessor`, `RegionBranchPoint`, and `InvocationBounds` describe region-branch graph edges and execution counts. Mapping aliases relate successor operands and inputs. Utilities include branch verifier helpers, mutual-exclusion/repetitive-region queries, canonicalization pattern population, and region-branch inlining pattern hooks. `OpTrait::ReturnLike` verifies terminator/zero-result/zero-successor invariants.

## Control Flow
Branch verification checks successor operand/type consistency. Region-branch utilities query interface methods to build graph relationships. Inline stream operators render parent/region branch points. `SuccessorOperands` maps produced operands to leading block arguments and forwarded operands to the rest.

## Dependencies
Includes op definition, operation, pattern matching, LLVM pointer union/STL extras/raw ostream, and generated `ControlFlowInterfaces.h.inc`.

## Integration Points
Used by branch terminators, structured control-flow ops, analyses, canonicalization patterns, and transformations that reason about region execution and value forwarding.

## Risks
Produced operands cannot be sliced/erased through forwarded operand APIs. Region branch correctness depends on every relevant terminator implementing `RegionBranchTerminatorOpInterface`. Default replacement builder intentionally is unreachable.

## Test and Build Signals
Verifier tests for branch operands/types, return-like trait tests, region-branch canonicalization/inlining tests, and analyses for mutual exclusion/repetition validate behavior.

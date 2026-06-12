# Research: sources/llvm-project/mlir/include/mlir/Support/WalkResult.h

## Purpose
This header defines the result type used to control MLIR walk traversal.

## Important APIs/Data Structures
`WalkResult` stores one of `Interrupt`, `Advance`, or `Skip`. It can be constructed from `LogicalResult`, where failure interrupts and success advances, and from diagnostics, which also interrupt. Static factories are `interrupt`, `advance`, and `skip`; predicates are `wasInterrupted` and `wasSkipped`.

## Control Flow
Walk callbacks return `WalkResult`. The walk driver stops traversal on interrupt, continues on advance, or skips unvisited nested elements of the current operation, region, or block on skip.

## Dependencies
It depends on `mlir/Support/LLVM.h` for logical result helpers and forward declares diagnostic classes.

## Integration Points
IR walking APIs, `StateStack::stackWalk`, analyses, transformations, and verification callbacks use this type to express traversal control without throwing exceptions.

## Risks
`skip` semantics depend on the walker and only skip nested elements not already visited. Constructing from a diagnostic always interrupts, which is convenient but can hide intent if a diagnostic is recoverable.

## Test/Build Signals
Tests should verify equality, logical-result conversion, diagnostic conversion, and walker behavior for advance, skip, and interrupt callbacks in pre-order and post-order traversal contexts.

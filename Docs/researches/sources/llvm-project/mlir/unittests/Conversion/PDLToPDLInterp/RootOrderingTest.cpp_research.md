# Research: sources/llvm-project/mlir/unittests/Conversion/PDLToPDLInterp/RootOrderingTest.cpp

## Purpose
This file tests optimal root ordering for the PDL-to-PDLInterp conversion. It verifies that `OptimalBranching` selects minimum-cost branching structures and returns a deterministic preorder traversal for simple graphs and a contraction case.

## Important APIs/Data Structures
The test uses `RootOrderingGraph`, `OptimalBranching`, `OptimalBranching::EdgeList`, MLIR `Value`, `MLIRContext`, `Block`, `OpBuilder`, and `arith::ConstantIntOp`. The `RootOrderingTest` fixture creates four dummy values that act as graph vertices.

## Control Flow
The fixture loads the arithmetic dialect, creates constant operations in a block, and exposes a `check` helper. Each test populates directed graph edge costs, constructs `OptimalBranching` with `v[0]` as root, checks the solved cost, verifies preorder traversal, and confirms parent lookup entries for the selected edges.

## Dependencies
The file includes the conversion implementation header `../lib/Conversion/PDLToPDLInterp/RootOrdering.h`, arithmetic dialect IR, builders, MLIR context, and gtest. It relies on `MLIRArithDialect` and `MLIRPDLToPDLInterp` linkage from the adjacent CMake file.

## Integration Points
Root ordering affects how PDL patterns are lowered into interpreter checks. These tests protect the graph algorithm that chooses branching roots and parent relationships for efficient matching.

## Risks
The tests use synthetic values rather than full PDL pattern IR, so they isolate the graph algorithm but do not cover extraction of graph costs from real patterns. Tie-breaking depends on graph insertion and traversal behavior; changes there can require expectation updates.

## Test/Build Signals
Passing `RootOrderingTest.simpleA`, `simpleB`, `simpleC`, and `contraction` confirms optimal branching cost calculation, parent map population, and preorder traversal are stable.

# Research: sources/llvm-project/mlir/test/python/dialects/cf.py

## Purpose
This Python test verifies control-flow branch successor access and mutation through the Python bindings.

## Important APIs/Data Structures
It uses `Operation.create` to build a custom parent op with one region, `Block` creation through region block lists, `InsertionPoint`, and `cf.BranchOp`. The important API is the `successors` sequence on branch operations.

## Control Flow
The test creates three blocks in a custom region. It creates two branch ops targeting `block1`, prints successor blocks and successor counts, then rewrites `br1.successors[0]` to `block2` and prints updated successor relationships.

## Dependencies
The test depends on core MLIR Python IR bindings, cf dialect bindings, successor mutation support, and FileCheck. It enables unregistered dialects for the custom parent and terminator operations.

## Integration Points
This file protects Python access to operation successors, which is required for CFG construction and mutation in Python-based IR transformations.

## Risks
Printed predecessor comments are sensitive to block numbering and successor updates. The test uses custom unregistered operations, so verifier semantics are not the focus.

## Test/Build Signals
The run line is `%PYTHON %s | FileCheck %s`. Passing means branch successors can be read, counted, and reassigned through Python.

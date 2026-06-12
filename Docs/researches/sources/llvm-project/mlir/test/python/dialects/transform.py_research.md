# Research: sources/llvm-project/mlir/test/python/dialects/transform.py

## Purpose

`transform.py` validates core transform dialect Python builders, type wrappers, sequence construction, PDL matching, named sequences, handle manipulation, registered pass application, and foreach regions.

## Important APIs/Data Structures

Important APIs include `transform.AnyOpType`, `AnyValueType`, `AnyParamType`, `OperationType`, `SequenceOp`, `NamedSequenceOp`, `YieldOp`, `PDLMatchOp`, `GetParentOp`, `MergeHandlesOp`, `ApplyPatternsOp`, `ApplyRegisteredPassOp`, `ReplicateOp`, `ForeachOp`, and convenience helpers such as `transform.sequence`, `named_sequence`, `get_parent_op`, and `apply_registered_pass`.

## Control Flow

Each `run` test constructs a fresh module and emits one transform script fragment. The file starts with transform type printing, then exercises sequence nesting and extras helpers, emits PDL pattern containers, builds named sequences, manipulates operation handles, creates apply-patterns regions, describes pass pipelines, and finally constructs foreach bodies with op/value/param yields.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.pdl`.

## Integration Points

This file is the central Python binding check for transform IR assembly. It ensures transform scripts can be emitted from Python before they are consumed by transform interpreter or pass pipelines.

## Risks

Transform ops have strict handle type, consumed/readonly, region, and attribute contracts. Builder overload changes can break convenience wrappers. The test is textual and can be affected by assembly-format churn.

## Test/Build Signals

The `%PYTHON | FileCheck` run has labels for each transform feature and checks operation names, attributes, result types, and nested region bodies.

# Research: sources/llvm-project/mlir/test/python/dialects/transform_loop_ext.py

## Purpose

`transform_loop_ext.py` tests loop transform extension op builders.

## Important APIs/Data Structures

The file uses `loop.OutlineOp`, `loop.PeelOp`, `loop.PipelineOp`, `loop.UnrollOp`, transform sequences, PDL operation types, and loop-specific attributes such as peel front and pipeline options.

## Control Flow

The runner creates a transform sequence target. Tests emit each loop transform in compact or attribute form and print the resulting module.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, `mlir.dialects.pdl`, and `mlir.dialects.transform.loop`.

## Integration Points

It confirms Python can assemble loop transform scripts that target PDL/operation handles.

## Risks

Loop transform options are attribute-sensitive and may accept several overload forms. This test validates IR emission, not loop transformation execution.

## Test/Build Signals

FileCheck matches `transform.loop.*` operations emitted by the Python builders.

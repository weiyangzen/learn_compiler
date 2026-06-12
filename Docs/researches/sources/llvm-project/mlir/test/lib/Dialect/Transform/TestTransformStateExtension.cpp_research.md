# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/TestTransformStateExtension.cpp

## Purpose
This file implements payload mapping update behavior for a custom Transform state extension.

## Important APIs/Data Structures
The key method is `TestTransformStateExtension::updateMapping(Operation *previous, Operation *updated)`. It uses `TransformState::Extension` helper methods such as `getHandlesForPayloadValue`, `replacePayloadValue`, and `replacePayloadOp`.

## Control Flow
The method first checks whether any tracked result handles would be lost if the replacement operation has fewer results. It then zips old and new results to replace payload value mappings and finally replaces the payload operation mapping.

## Dependencies
It depends on `TestTransformStateExtension.h`, Transform state interfaces, operation/result APIs, and LLVM zip iteration.

## Integration Points
`TestRemapOperandPayloadToSelfOp` in the Transform extension calls this method to remap a handle from a previous payload op to the transform op itself.

## Risks
The method permits replacement with fewer results only when omitted old results have no tracked handles. Incorrect mapping updates can leave transform handles inconsistent with payload IR.

## Test and Build Signals
Build validates extension helper APIs. Lit tests exercise payload op replacement/remapping and expect diagnostics when tracked values would be dropped.

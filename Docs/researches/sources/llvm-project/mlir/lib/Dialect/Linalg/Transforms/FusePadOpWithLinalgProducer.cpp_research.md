# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/FusePadOpWithLinalgProducer.cpp

## Purpose
This file implements a pattern that fuses a `linalg.generic -> tensor.pad` chain into a padded destination update. Instead of padding the producer result afterward, it creates a full padded tensor, fills it with the padding value, computes the producer into a slice of that tensor, and inserts the computed slice back.

## Important APIs/data structures
The key pattern is `FusePadOp`, an `OpRewritePattern<tensor::PadOp>`. The exported population function is `mlir::linalg::populateFuseTensorPadWithProducerLinalgOpPatterns`.

The pattern uses `tensor::PadOp`, `linalg::GenericOp`, `reifyResultShapes`, `tensor::EmptyOp`, `linalg::FillOp`, `tensor::ExtractSliceOp`, and `tensor::InsertSliceOp`. It also uses destination-style mutation via `setDpsInitOperand`.

## Control Flow
The rewrite requires a constant padding value and a source defined by `linalg.generic`. It further requires all iterator types to be parallel and must be able to reify the pad result shape. It creates an empty tensor of the padded result shape, fills it with the pad value, computes slice offsets from low padding, computes source sizes from static shape or `tensor.dim`, extracts the slice to be overwritten, clones the original generic op, replaces the relevant destination operand in the clone with the slice, and replaces the pad with an insert-slice of the cloned result into the filled tensor.

## Dependencies
This file depends on Linalg transform declarations and Linalg IR. It also relies on tensor dialect operations through included Linalg headers.

## Integration Points
The pattern is useful before bufferization or tiling when padding can be represented as destination initialization plus partial computation. It integrates with tensor canonicalization around extract/insert slices and with Linalg generic producers.

## Risks
The implementation currently restricts producers to `linalg.generic` and all-parallel loops. It fills the entire padded tensor, even though only boundaries need padding. The clone keeps the original operation body and operands except for one destination, so multi-result producer behavior depends on correctly selecting `resultNumber`.

## Test/build signals
Tests should cover static and dynamic source shapes, nonzero low padding offsets, multi-result generic producers, and constant pad values. Negative tests should include non-constant padding, non-generic producers, reductions, and shape reification failure.

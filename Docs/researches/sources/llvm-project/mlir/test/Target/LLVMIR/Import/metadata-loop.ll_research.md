# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/metadata-loop.ll

## Purpose

Regression coverage for importing LLVM loop metadata into MLIR LLVM loop annotation attributes.

## Important APIs and Data Structures

Covers access groups, `llvm.loop` metadata, vectorize/interleave/unroll/unroll-and-jam/LICM/distribute/pipeline/peel/unswitch annotations, parallel accesses, followup loop metadata, mustprogress, and debug start/end locations. Expected structures include `#llvm.loop_annotation`, `#llvm.loop_vectorize`, `#llvm.loop_unroll`, `#llvm.access_group`, and fused debug locations.

## Control Flow

Each split-input section creates a loop with branch metadata. During import, loop metadata nodes are decoded into attribute objects and attached to imported `llvm.br` operations; referenced access groups and followup annotations are imported only when used.

## Dependencies

Depends on LLVM metadata parser, debug metadata import, MLIR LLVM dialect loop/access-group attribute support, split-input handling, and FileCheck DAG matching.

## Integration Points

Central importer coverage for loop optimization hints. Downstream LLVM dialect transforms and export rely on these attributes to preserve optimizer directives.

## Risks

Loop metadata has many optional operands and followup references; mistakes can swap disable/enable polarity, drop nested followups, import unused access groups, or lose debug-location scoping.

## Test and Build Signals

Runs `mlir-translate -import-llvm -split-input-file %s | FileCheck %s`; the many CHECK-DAG and CHECK-LABEL lines verify attribute construction and attachment.

# Research: sources/llvm-project/mlir/unittests/IR/RemarkTest.cpp

## Purpose
This file tests MLIR optimization remark emission through LLVM YAML streaming, diagnostic emission, custom streamers, final/deduplicating policy, remark argument attributes, string ownership, and remark linking.

## Important APIs/Data Structures
Key APIs include `remark::enableOptimizationRemarksWithLLVMStreamer`, `remark::enableOptimizationRemarks`, `RemarkCategories`, `RemarkEmittingPolicyAll`, `RemarkEmittingPolicyFinal`, `remark::passed/analysis/missed/failed`, `RemarkOpts`, `remark::metric/reason/suggest`, `Remark::Arg`, and `RemarkId`.

## Control Flow
Tests configure remark engines in an `MLIRContext`, emit categorized remarks, then inspect YAML files, captured diagnostics, or custom stderr output. Additional tests verify no output without setup, policy-final behavior, attribute-backed arguments, copied dynamic string data after scope exit, and `relatedTo` linking between remarks.

## Dependencies
Dependencies include builtin attributes/types, diagnostics, remarks, remark streamer, LLVM remark format/streaming, filesystem, YAML parser headers, gtest, and gmock.

## Integration Points
The file validates remark infrastructure that connects MLIR diagnostics and optimization remarks to LLVM remark streaming and custom consumers.

## Risks
YAML and diagnostic text checks are substring-based but still depend on formatting conventions. Tests create temporary files and capture stderr, so environment and buffering issues can affect failures.

## Test/Build Signals
Passing tests signal correct category filtering, YAML output ordering/content, diagnostic remark formatting, custom streamer dispatch, final policy emission, safe string ownership, attribute argument storage, and remark ID linkage.

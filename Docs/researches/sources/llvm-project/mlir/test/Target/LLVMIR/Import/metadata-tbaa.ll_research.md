# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/metadata-tbaa.ll

## Purpose

This LLVM IR regression test verifies type-based alias analysis metadata import when LLVM IR is imported into MLIR.

## Important APIs and Data Structures

The key source constructs are TBAA root, scalar type, struct tag, and access tag metadata. The expected imported representation is MLIR LLVM TBAA metadata attributes on loads, stores, memcpy, memset, and calls.

## Control Flow

The file is driven by `mlir-translate` and FileCheck. LLVM IR is parsed, module/function/instruction metadata or attributes are converted by the LLVMIR importer, and CHECK lines validate the resulting MLIR. Split-input files test multiple independent cases in one source where present.

## Dependencies

Depends on the LLVM IR parser, MLIR LLVMIR import support, LLVM dialect attribute/type printers, `mlir-translate`, and FileCheck.

## Integration Points

Part of `mlir/test/Target/LLVMIR/Import`; it guards the import contract for LLVM dialect users that rely on preserving this LLVM IR feature.

## Risks

The main risks are silent attribute/metadata loss, spelling changes in MLIR assembly, incorrect type conversion, and insufficient negative coverage for malformed metadata or unsupported variants.

## Test and Build Signals

RUN: mlir-translate -import-llvm -split-input-file %s | FileCheck %s; 40 check/diagnostic lines in this file.

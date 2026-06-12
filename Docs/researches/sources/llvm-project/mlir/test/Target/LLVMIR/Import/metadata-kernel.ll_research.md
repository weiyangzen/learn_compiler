# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/metadata-kernel.ll

## Purpose

This LLVM IR regression test verifies OpenCL/SPIR-style kernel metadata import when LLVM IR is imported into MLIR.

## Important APIs and Data Structures

The key source constructs are `!vec_type_hint`, `!work_group_size_hint`, `!reqd_work_group_size`, and `!intel_reqd_sub_group_size`. The expected imported representation is function attributes such as `vec_type_hint` and work-group size arrays.

## Control Flow

The file is driven by `mlir-translate` and FileCheck. LLVM IR is parsed, module/function/instruction metadata or attributes are converted by the LLVMIR importer, and CHECK lines validate the resulting MLIR. Split-input files test multiple independent cases in one source where present.

## Dependencies

Depends on the LLVM IR parser, MLIR LLVMIR import support, LLVM dialect attribute/type printers, `mlir-translate`, and FileCheck.

## Integration Points

Part of `mlir/test/Target/LLVMIR/Import`; it guards the import contract for LLVM dialect users that rely on preserving this LLVM IR feature.

## Risks

The main risks are silent attribute/metadata loss, spelling changes in MLIR assembly, incorrect type conversion, and insufficient negative coverage for malformed metadata or unsupported variants.

## Test and Build Signals

RUN: mlir-translate -import-llvm %s | FileCheck %s; 8 check/diagnostic lines in this file.

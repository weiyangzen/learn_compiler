# Research: sources/llvm-project/mlir/include/mlir/Remark/RemarkStreamer.h

## Purpose
This header declares the LLVM-backed MLIR optimization remark streamer, which writes MLIR remarks through LLVM's remark streaming formats.

## Important APIs/Data Structures
`detail::LLVMRemarkStreamer` derives from `MLIRRemarkStreamerBase`. It provides `createToFile`, overrides `streamOptimizationRemark`, `finalize`, and owns a `llvm::ToolOutputFile` plus `llvm::remarks::RemarkStreamer`. The public helper `enableOptimizationRemarksWithLLVMStreamer` installs file-based optimization remark streaming on an `MLIRContext`.

## Control Flow
Clients call `enableOptimizationRemarksWithLLVMStreamer` with a context, path, format, emitting policy, categories, and optional emit-remark mirroring. The helper creates a streamer to file, attaches it to the remark infrastructure, filters categories, streams remarks, finalizes, and keeps the output file alive until the LLVM streamer is destroyed.

## Dependencies
It depends on MLIR remarks support, LLVM remarks streaming, and `ToolOutputFile`.

## Integration Points
This is the bridge between MLIR's remark API and LLVM's YAML or bitstream remark ecosystem. Tools use it when they want optimization remarks emitted to a file in LLVM-compatible formats.

## Risks
The member order matters because `RemarkStreamer` must be destructed before the output file. File creation can fail, formats must match LLVM remark support, and category filtering must agree with the configured emitting policy.

## Test/Build Signals
Tests should enable remark output to YAML and bitstream paths, emit representative remarks, verify category filtering and optional diagnostic printing, and confirm `finalize` keeps output files valid.

# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/Transforms/EnableArmStreaming.cpp

## Purpose
This file implements a function pass that enables Arm SME Streaming SVE mode and optionally ZA state by adding LLVM-facing attributes to `func.func` operations.

## Important APIs/data structures
The pass is `EnableArmStreamingPass`, generated from ArmSME pass TableGen. It uses `ArmStreamingMode`, `ArmZaMode`, `ArmSMETileOpInterface`, `VectorType`, and the ignore attribute `llvm.enable_arm_streaming_ignore`.

## Control Flow
The pass first rejects mutually exclusive `if-required-by-ops` and `if-scalable-and-supported` options. If required by ops, it walks the function and exits unless an ArmSME tile op is present. If scalable-and-supported, it walks for scalable vector operands/results while rejecting gather/scatter operations. It then skips ignored functions and disabled streaming mode. Otherwise it adds a discardable `llvm.<streaming-mode>` unit attribute and, when requested, a `llvm.<za-mode>` unit attribute.

## Dependencies
Dependencies include ArmSME IR, generated pass declarations/enums, and Func IR.

## Integration Points
This pass prepares MLIR functions for LLVM/AArch64 SME backend behavior. The backend interprets the emitted attributes to manage streaming mode and ZA state.

## Risks
The scalable-and-supported path contains a FIXME: it conservatively substitutes static target-feature reasoning and rejects gather/scatter. ZA is only enabled when streaming mode is enabled.

## Test/build signals
Built in `MLIRArmSMETransforms`. Tests should cover attribute emission, ignore behavior, disabled mode, tile-op gating, scalable-vector gating, gather/scatter rejection, and option conflict diagnostics.

# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/ROCDLAttachTarget.cpp

## Purpose
Implements the pass that attaches `#rocdl.target` attributes to matching GPU modules for AMDGPU/ROCDL compilation.

## Important APIs/data structures
Defines `ROCDLAttachTarget`, generated from `GpuROCDLAttachTargetBase`. It builds `ROCDLTargetAttr` with optimization level, triple, chip, features, ABI version, flags, and link libraries.

## Control Flow
`getFlags` creates a dictionary for wave64, fast, denormal, finite-only, unsafe-math, and sqrt behavior options. `runOnOperation` creates the target, finds `gpu::GPUModuleOp`s in regions, filters by regex, appends and uniquifies targets, and updates the module.

## Dependencies
Depends on GPU dialect, ROCDL dialect and target support, pass infrastructure, builders, and LLVM regex.

## Integration Points
Prepares GPU modules for ROCDL serialization by `gpu-module-to-binary`. It declares `ROCDL::ROCDLDialect` as a dependent dialect.

## Risks
Boolean options are encoded as presence or absence of flags, with some inverted names such as `no_wave64` and `unsafe_sqrt`. Regex mismatch silently leaves modules untouched.

## Test/build signals
Tests should verify each flag, ABI version propagation, link library arrays, module filtering, duplicate handling, and target consumption by module serialization.

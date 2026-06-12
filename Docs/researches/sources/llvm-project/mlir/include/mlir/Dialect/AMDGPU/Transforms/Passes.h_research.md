# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/Transforms/Passes.h

## Purpose
Exposes AMDGPU transform pass declarations, pass registration, and pattern population entry points.

## Important APIs/data structures
Generated declarations are requested for `AMDGPUEmulateAtomicsPass`, `AMDGPUResolveStridedMetadataPass`, and `AMDGPUMaskedLoadToLoadPass`. Manual APIs populate rewrite patterns for atomic emulation, strided metadata resolution, and masked-load lowering.

## Control flow
Consumers include this header, then either call generated pass constructors/registration or invoke pattern population functions directly. Atomic emulation also configures a `ConversionTarget`.

## Dependencies
Includes AMDGPU `Chipset.h`, MLIR pattern matching, and pass infrastructure. Forward-declares `ConversionTarget`.

## Integration points
Connects AMDGPU transform implementations to the MLIR pass pipeline and to custom conversion pipelines that want only the rewrite patterns.

## Risks
The comment mentions TOSA, which is likely stale and may confuse maintainers. Pattern APIs depend on `Chipset` parsing/semantics, so incorrect chipset defaults can change legalizations.

## Test/build signals
Build should generate `Passes.h.inc`. Pass pipeline tests should exercise pass registration names, while rewrite tests should call pattern population APIs in conversion pipelines.

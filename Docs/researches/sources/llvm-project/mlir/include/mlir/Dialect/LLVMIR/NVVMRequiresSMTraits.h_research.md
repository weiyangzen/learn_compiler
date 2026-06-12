# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMRequiresSMTraits.h

## Purpose
Defines the C++ side of the NVVM "requires SM" operation trait used by NVVM dialect operations to declare the NVIDIA Streaming Multiprocessor versions they require. It also provides compatibility logic for ordinary minimum SM requirements, family-specific `f` suffix requirements, and architecture-accelerated `a` suffix requirements.

## Important APIs/data structures
- `mlir::NVVM::NVVMCheckSMVersion` stores encoded full SM requirements in `llvm::SmallVector<unsigned> fullSmVersionList`.
- `NVVMCheckSMVersion::isCompatibleWith` checks whether a target encoded SM version satisfies any required encoded SM version.
- `NVVMCheckSMVersion::getTargetFullSmVersionFromStr` parses strings like `sm_100`, `sm_100f`, and `sm_100a` into the file's integer encoding.
- `NVVMCheckSMVersion::isMinimumSMVersion` recognizes baseline SM versions at or above SM 20.
- `mlir::OpTrait::NVVMRequiresSM<FullSMVersions...>::Impl` exposes `getRequiredMinSMVersion()` through `mlir::NVVM::RequiresSMInterface::Trait`.

## Control flow
The trait is instantiated with one or more encoded full SM versions. At query time, `getRequiredMinSMVersion()` constructs an `NVVMCheckSMVersion`; callers pass a target encoded SM to `isCompatibleWith`. Compatibility dispatches by suffix kind: `a` requirements require exact SM version and `a` target features, `f` requirements require matching family and at least the requested version, and base requirements use numeric greater-than-or-equal comparison.

## Dependencies
Includes `mlir/IR/OpDefinition.h`, `mlir/IR/StorageUniquerSupport.h`, and `llvm/ADT/StringExtras.h`. It includes generated declarations from `NVVMRequiresSMTraits.h.inc`, which are produced from the companion TableGen interface definitions.

## Integration points
The file is consumed by NVVM operation definitions that attach `NVVMRequiresSM` traits generated from `NVVMRequiresSMTraits.td`. Downstream verification or target compatibility passes can query `RequiresSMInterface` uniformly without knowing which concrete trait parameterization was used.

## Risks
The integer encoding reserves only the final decimal digit for suffix state, so every producer must use the same base/family/accelerated offsets. `getTargetFullSmVersionFromStr` assumes a non-empty `sm_`-style string and does not surface parse failure in this declaration, so malformed inputs must be validated by callers or implementation code. Compatibility for `a` features is exact-version, while base SM compatibility is monotonic, making accidental suffix loss semantically significant.

## Test/build signals
Build coverage comes from compiling the generated `NVVMRequiresSMTraits.h.inc` include and any NVVM ops using the trait. Behavioral tests should include parsing base, `f`, and `a` SM strings and verifying target compatibility boundaries such as `sm_100f` versus other SM 10x-family targets.

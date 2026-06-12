# Research: sources/rust/library/std_detect/src/detect/os/windows/aarch64.rs

## Purpose
This file implements Windows runtime CPU feature detection for AArch64 and Arm64EC targets in `std_detect`. It translates Win32 `IsProcessorFeaturePresent` processor feature constants into internal `Feature` bits stored in a `cache::Initializer`.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`: the only exported file-local API, returning the initialized feature bitset.
- `Feature`: internal enum of Rust/stdarch target features such as `fp`, `asimd`, `crc`, `lse`, `sve2`, `aes`, `sha2`, and `sha3`.
- `cache::Initializer`: mutable feature-cache builder with `set`.
- Win32 FFI: `unsafe extern "system" fn IsProcessorFeaturePresent(ProcessorFeature: DWORD) -> BOOL`.
- Local `PF_ARM_*` constants mirror Windows SDK `winnt.h` values, including newer SVE, LSE2, SHA3/SHA512, I8MM, FP16, and BF16 constants not fully documented by the linked Win32 page.

## Control Flow
`detect_features` creates an empty initializer, defines an `enable_feature` closure, then enters one unsafe block to call `IsProcessorFeaturePresent` for each Windows processor feature code. Simple one-to-one mappings set the matching Rust feature when Windows reports availability. Composite mappings are handled explicitly: SVE AES requires both SVE AES and PMULL128 flags, `sha3` requires both SHA3 and SHA512 flags, and the legacy crypto flag enables `aes`, `pmull`, and `sha2`. `rdm` is inferred from DotProd because Windows has no direct RDM processor-feature constant.

## Dependencies
The file depends only on `crate::detect::{Feature, cache}` and the Windows kernel API exposed through FFI. It does not call platform-neutral AArch64 register readers and does not depend on allocation or `std`.

## Integration Points
The returned `cache::Initializer` feeds the broader `std_detect` feature cache used by `is_aarch64_feature_detected!`. It is exercised indirectly by the Windows-specific AArch64 section of `tests/cpu-detection.rs`, which prints the same feature names exposed through the public detection macro.

## Risks
The biggest risk is stale or incorrect `PF_ARM_*` numeric constants, because the source comments note that public Microsoft documentation is not fully updated for AArch64. Derived features can also under-report or over-report if Windows changes semantics; `rdm` from DotProd and `sha3` from SHA3 plus SHA512 are intentional inferences. Unsupported features with no Windows detection path are forced false, which is safe but may limit optimized code paths.

## Test/Build Signals
Build success depends on the FFI signature and constants compiling for Windows AArch64/Arm64EC. Runtime smoke coverage appears in `std_detect/tests/cpu-detection.rs` under `aarch64_windows`, which prints the mapped features. The broader stdarch CI matrix includes `aarch64-pc-windows-msvc` and `arm64ec-pc-windows-msvc`, providing build and runtime coverage for this detection path.

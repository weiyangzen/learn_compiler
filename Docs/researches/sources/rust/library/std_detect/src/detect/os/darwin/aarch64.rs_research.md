# Research: sources/rust/library/std_detect/src/detect/os/darwin/aarch64.rs

## Purpose
This file implements AArch64 runtime feature detection on Darwin platforms using `sysctlbyname`.

## Important APIs/Data Structures
The helper `_sysctlbyname(&CStr) -> bool` queries integer sysctl flags. `detect_features` checks Apple `hw.optional.*` names for ARM FEAT_* capabilities and maps them to `Feature` cache bits.

## Control Flow
The detector gathers booleans for older Armv8 names and standard FEAT names, documents additional sysctl-exposed features that are not currently public, then enables feature bits with dependency checks such as AES requiring PMULL, MTE requiring MTE2, and SHA features requiring component algorithms plus ASIMD.

## Dependencies
It depends on `libc::sysctlbyname`, `core::ffi::CStr`, `Feature`, and `cache::Initializer`.

## Integration Points
`detect/mod.rs` selects this file for Darwin AArch64 targets; generated AArch64 macro calls reach it through the shared cache.

## Risks
Apple sysctl names may differ by OS version or product family. Some dependencies are simplified compared with Linux/LLVM mappings.

## Test/Build Signals
Darwin AArch64 builds and runtime feature checks validate this module; no local unit tests are present in this file.

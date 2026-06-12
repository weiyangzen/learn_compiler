# Research: sources/rust/compiler/rustc_target/src/spec/base/apple/mod.rs

## Purpose
Provides shared Apple target construction logic for macOS, iOS, tvOS, watchOS, visionOS, simulators, and Mac Catalyst.

## Important APIs/Data Structures
Important items are `Arch`, `TargetEnv`, `base`, `OSVersion`, and `deployment_target_env_var`. `Arch` maps Rust targets to LLVM architecture names, `crate::spec::Arch`, CPUs, and stack probes. `TargetEnv` maps simulator/Mac Catalyst into both `env` and legacy `cfg_abi`.

## Control Flow
`base` computes link environment removals, an unversioned LLVM target triple, and a `TargetOptions` literal with Darwin linker flavor, Mach-O format, Apple debug info, split debuginfo support, frame pointer policy, deployment/link environment defaults, and SSE2 Rust ABI for 32-bit x86. Helper functions format LLVM triple fragments, remove conflicting deployment variables, parse/format OS versions, and compute minimum deployment targets.

## Dependencies
Uses target spec enums for OS, env, ABI, binary format, debug format, linker flavor, stack probes, float ABI, and Rust ABI. It depends on standard parsing/formatting utilities and concrete `Target` metadata for deployment decisions.

## Integration Points
Concrete Apple target modules call `base` to obtain `TargetOptions`, LLVM target prefix, and target architecture. Codegen uses deployment-target helpers to version the LLVM target.

## Risks
Deployment target defaults are user-visible and tied to platform support docs. Environment variable removal can change cross-compilation behavior. LLVM target spelling, CPU baselines, and frame-pointer choices are ABI/debugging sensitive.

## Test/Build Signals
Apple target unit tests, simulator/Catalyst cfg checks, deployment target parsing, and compile/link tests with Xcode SDKs are the main signals.

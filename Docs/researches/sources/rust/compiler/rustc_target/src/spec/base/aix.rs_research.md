# Research: sources/rust/compiler/rustc_target/src/spec/base/aix.rs

## Purpose
Defines common `TargetOptions` for AIX targets.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important fields include `cfg_abi: VecExtAbi`, large code model, `cpu: pwr7`, big endian, XCOFF binary format, AIX archive format, explicit `/usr/lib/crt0_64.o` and `crti_64.o`, and `dll_suffix: .a`.

## Control Flow
`opts` constructs a single `TargetOptions` literal with AIX linker, object format, thread-local, rpath, and CRT defaults.

## Dependencies
Uses `rustc_abi::Endian` and spec enums for binary format, ABI, linker flavor, code model, CRT objects, OS, and link output kinds.

## Integration Points
Consumed by concrete AIX target specs as their shared base; it also integrates with XCOFF archive/link behavior and AIX CRT startup objects.

## Risks
Hard-coded absolute CRT paths and `ld` linker assumptions are host/toolchain-sensitive. XCOFF and AIX archive settings are ABI/build-format visible.

## Test/Build Signals
Signals are AIX target build/link smoke tests, XCOFF emission checks, and tests for dynamic executable startup with the configured CRT objects.

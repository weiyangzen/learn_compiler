# Research: sources/rust/compiler/rustc_target/src/spec/base/linux_gnu.rs

## Purpose
Defines GNU libc Linux target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`, setting `env: Gnu` over Linux defaults. It conditionally uses `rust-lld` through cc and enables self-contained linker mode when `CFG_DEFAULT_LINKER_SELF_CONTAINED_LLD_CC` is present.

## Control Flow
Builds a Linux base target, optionally mutates linker flavor and self-contained linker settings based on compile-time environment, then returns it.

## Dependencies
Depends on Linux base options, linker flavor enums, and `LinkSelfContainedDefault`.

## Integration Points
Used by glibc Linux targets; integrates build-configuration choice of default linker.

## Risks
Compile-time environment changes target defaults. Self-contained linker behavior must match distributed toolchain contents.

## Test/Build Signals
Linux GNU option tests should cover both with and without `CFG_DEFAULT_LINKER_SELF_CONTAINED_LLD_CC`, plus normal glibc linking.

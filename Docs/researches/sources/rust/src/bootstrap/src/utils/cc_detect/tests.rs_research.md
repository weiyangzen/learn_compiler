# Research: sources/rust/src/bootstrap/src/utils/cc_detect/tests.rs

## Purpose
This file tests the compiler detection helpers in `cc_detect.rs`, covering deterministic path construction and the main configured/default fill paths.

## Important APIs and Data Structures
The tests use `ndk_compiler`, `Language::{C,CPlusPlus}`, `new_cc_build`, `default_compiler`, `fill_target_compiler`, `fill_compilers`, `TargetSelection`, `Target`, `Build`, and `TestCtx`.

## Control Flow
The NDK tests construct expected tool paths for Android ARM and compare them against `ndk_compiler`. Language tests validate GCC and clang executable names. The `new_cc_build` and generic fallback tests instantiate a minimal build and target. The WASI test sets `build.wasi_sdk_path` and expects `<sdk>/bin/<triple>-clang`. Configured target tests insert dummy `cc`, `cxx`, `ar`, and `ranlib` paths and confirm they populate the build maps. Unconfigured and multi-target tests rely on host tool probing to ensure maps are filled.

## Dependencies
The file depends on sibling private functions, `core::config` target types, `utils::tests::TestCtx`, and external host compiler availability through the `cc` crate for probing tests.

## Integration Points
The tests exercise the same `Build` maps consumed by linker and native build helpers in `lib.rs`. They also validate that `bootstrap.toml`-like target configuration wins over automatic detection.

## Risks
Host probing tests can be environment-sensitive because they expect a usable compiler and archiver. The tests do not cover OpenBSD old-GCC fallback, musl-root compiler selection, VxWorks behavior, or failure paths for missing WASI SDK on CI.

## Test and Build Signals
Passing tests indicate stable Android/WASI path synthesis, correct language name mapping, and successful population of compiler, C++ compiler, archiver, and ranlib maps. Failures often signal host toolchain absence or changed `cc` crate probing behavior.

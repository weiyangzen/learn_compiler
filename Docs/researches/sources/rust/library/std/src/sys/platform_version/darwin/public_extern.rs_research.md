# Research: sources/rust/library/std/src/sys/platform_version/darwin/public_extern.rs

## Purpose

This file exports weak Clang-compatible Apple availability-check symbols from std. They let C, Objective-C, or Swift code linked with Rust check whether the current OS version meets a requested deployment version.

## Important APIs/Data Structures

Important functions are `__isPlatformVersionAtLeast` and `__isOSVersionAtLeast`. Both use `pack_i32_os_version` and `current_version`.

## Control Flow

Each function packs the requested version and compares it with the cached current version. `__isPlatformVersionAtLeast` also defines the current target's base Mach-O platform and debug-asserts that the caller's platform matches.

## Dependencies

The file depends on Darwin version packing and lookup from the parent module, weak linkage, `#[rustc_std_internal_symbol]`, and Apple platform constants encoded through cfgs.

## Integration Points

These symbols replace or complement compiler-rt availability helpers when Rust links Apple platform code. They are included by `darwin/mod.rs`.

## Risks

The implementation currently does not support zippered binaries or variant platform checks. Weak symbol behavior must coexist with compiler-rt. The functions abort indirectly if version lookup panics.

## Test/Build Signals

Tests should call both exported functions for low, current, and high versions; verify saturating inputs; and validate platform constants across macOS, iOS, tvOS, watchOS, and visionOS builds.

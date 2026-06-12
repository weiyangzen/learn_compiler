# Research: sources/rust/library/Cargo.toml

## Purpose
This manifest defines the Rust standard library Cargo workspace and build profiles used for library, sysroot, and test crates. It also patches selected crates to in-tree workspace implementations.

## Important APIs and Data Structures
The workspace uses Cargo feature `profile-rustflags` and resolver `1`. Members are `std`, `sysroot`, `coretests`, and `alloctests`; `stdarch` and `windows_link` are excluded because they have independent workspace handling.

Profile sections tune `compiler_builtins`, symbolication dependencies, `panic_abort`, and a custom `dist` profile. Patch entries redirect `rustc-std-workspace-core`, `rustc-std-workspace-alloc`, `rustc-std-workspace-std`, and `windows-sys` to local paths.

## Control Flow
Cargo interprets the manifest to choose workspace members, resolve patches, and apply profile-specific codegen/rustflags. The `dist` profile inherits from release but forces one codegen unit, limited debug info, embedded bitcode, and non-leaf frame pointers.

## Dependencies
The manifest references local paths under `library/` for workspace shims and `windows-sys`. It depends on Cargo support for unstable profile rustflags.

## Integration Points
Bootstrap uses this workspace to build standard-library crates and prebuilt distribution artifacts. The `Cargo.lock` file records the resolved dependency graph. Profile settings directly influence binary size, link time, unwind behavior, and compatibility with downstream LTO.

## Risks
Changing workspace members or patches can alter what bootstrap builds. Profile changes may affect symbol conflicts, link performance, panic strategy, debuginfo size, or distributed artifact compatibility. Resolver `1` is an explicit compatibility choice and changing it could affect feature unification.

## Test and Build Signals
Run Cargo metadata/builds for library workspace targets and bootstrap library builds. Distribution artifacts should be checked for embedded bitcode and frame-pointer expectations. Panic abort crates should continue compiling with `-Cpanic=abort` in dev, release, and dist profiles.

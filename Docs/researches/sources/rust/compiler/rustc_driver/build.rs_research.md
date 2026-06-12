# Research: sources/rust/compiler/rustc_driver/build.rs

## Purpose

`build.rs` configures platform-specific build behavior for the `rustc_driver` dylib, especially Windows MSVC resource metadata.

## Important APIs/Data Structures

The script uses `compile_windows_resource_file` and `VersionInfoFileType::Dll` from `rustc_windows_rc`. Public build-script outputs are Cargo directives printed to stdout.

## Control Flow

`main` reads `CARGO_CFG_TARGET_OS` and `CARGO_CFG_TARGET_ENV`. For `windows` plus `msvc`, it calls `set_windows_dll_options`, which compiles a `rustc_driver_resource` resource file and emits a `cargo:rustc-link-arg` pointing at it. Other targets emit `cargo:rerun-if-changed=build.rs` to avoid needless reruns.

## Dependencies

Dependencies are `std::{env, path}` and the `rustc_windows_rc` build dependency declared in the manifest.

## Integration Points

The script integrates with Cargo's build-script protocol and Windows linker behavior. It contributes version/resource metadata to the `rustc_driver` DLL.

## Risks

The target detection relies on Cargo-provided environment variables. Incorrect link-arg emission can break Windows MSVC builds, while missing rerun directives can cause unnecessary rebuilds.

## Test/Build Signals

Successful non-Windows builds should show only the rerun directive. Windows MSVC builds should produce and link the resource file without linker errors.

# Research: sources/rust/compiler/rustc/build.rs

## Purpose
The build script customizes the `rustc-main` executable build, mainly for Windows MSVC. On that platform it embeds a Windows resource and application manifest into `rustc.exe`; elsewhere it minimizes rebuild churn.

## Important APIs/Data Structures
The script uses `std::env`, `std::path`, and `rustc_windows_rc::{compile_windows_resource_file, VersionInfoFileType}`. The key functions are `main`, `set_windows_exe_options`, `set_windows_resource`, and `set_windows_manifest`.

## Control Flow
`main` reads `CARGO_CFG_TARGET_OS` and `CARGO_CFG_TARGET_ENV`. If the target is Windows MSVC, it calls the resource and manifest setup helpers. Otherwise it emits `cargo:rerun-if-changed=build.rs` so Cargo does not rerun the script unnecessarily.

## Dependencies
The build dependency is `rustc_windows_rc`, declared in the crate manifest. The script also depends on the presence of `Windows Manifest.xml` in the current crate directory for MSVC builds.

## Integration Points
The emitted `cargo:` lines feed Cargo and rustc linker arguments. `set_windows_resource` links the generated resource file. `set_windows_manifest` embeds the manifest into the `rustc-main` binary and turns linker warnings into errors with `/WX`.

## Risks
The script unwraps `env::current_dir()` and `manifest.to_str()`, so unusual current directories or non-UTF-8 paths would panic. Windows-specific linker arguments are scoped with `cargo:rustc-link-arg-bin=rustc-main`; incorrect binary naming would prevent manifest embedding. Non-Windows rerun behavior intentionally only tracks `build.rs`.

## Test/Build Signals
For non-Windows builds, the signal is a stable Cargo build with no repeated build-script reruns. For Windows MSVC, successful linking of `rustc-main` with embedded resources, no `/WX` warnings, and reruns when `Windows Manifest.xml` changes are the relevant signals.

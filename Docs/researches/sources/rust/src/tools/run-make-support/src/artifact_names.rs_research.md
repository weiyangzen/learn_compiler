# Research: sources/rust/src/tools/run-make-support/src/artifact_names.rs

## Purpose
This module builds target-specific filenames for static libraries, dynamic libraries, import libraries, Rust rlibs, and executables.

## Important APIs/Data Structures
Public APIs are `static_lib_name`, `dynamic_lib_name`, `dynamic_lib_extension`, `msvc_import_dynamic_lib_name`, `rust_lib_name`, and `bin_name`. It relies on `target()` and `is_windows_msvc()` from target helpers.

## Control Flow
Each helper validates or inspects the target triple and formats the expected artifact name. Dynamic library extension maps Apple to `dylib`, Windows to `dll`, AIX to `a`, and others to `so`. Executable names add suffixes such as `.exe`, `.efi`, `.wasm`, or `.ptx`.

## Dependencies
It depends on `crate::target` and `crate::targets::is_windows_msvc`.

## Integration Points
Native build helpers and run-make tests use these names when compiling and locating artifacts across platforms.

## Risks
Target detection is string-based and can miss future target naming conventions. Whitespace validation prevents obvious invalid library names but not all filesystem-invalid names.

## Test/Build Signals
No local tests. Downstream cross-platform run-make tests validate naming through successful artifact lookup and linking.

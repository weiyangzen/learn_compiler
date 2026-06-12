# Research: sources/rust/compiler/rustc_windows_rc/Cargo.toml

## Purpose

This manifest defines `rustc_windows_rc`, a small helper crate used by compiler build scripts to generate and compile Windows resource files containing Rust compiler version metadata.

## Important APIs and Data Structures

- Package metadata: name `rustc_windows_rc`, version `0.0.0`, edition `2024`.
- Dependency: `find-msvc-tools = "0.1.2"`, used to locate `rc.exe` when an override is not supplied.
- Tidy comments mark the dependency list for alphabetical checking.

## Control Flow

Cargo builds this library for build-script use. Its runtime behavior is in `src/lib.rs`; the manifest only wires in the MSVC tool-discovery dependency required on Windows targets.

## Dependencies

The external dependency is `find-msvc-tools`. The crate also relies on Cargo build-script environment variables at runtime, but those are not expressed in the manifest.

## Integration Points

Compiler crates that need Windows `.res` metadata can depend on this crate from their build scripts, call its library API, and emit the resulting resource file to the linker. It integrates with Rust bootstrap and Windows MSVC toolchains.

## Risks

If `find-msvc-tools` changes discovery behavior, resource compilation may fail on Windows builders. Edition or dependency changes must remain compatible with the bootstrap compiler. Missing tidy markers or unsorted dependencies can fail repository checks.

## Test and Build Signals

Signals include compiling the crate on supported bootstrap hosts and successful Windows/MSVC builds that locate `rc.exe` or honor `RUSTC_WINDOWS_RC`. Tidy should accept the manifest dependency ordering.

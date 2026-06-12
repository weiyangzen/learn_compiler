# Research: sources/rust/compiler/rustc_windows_rc/src/lib.rs

## Purpose

`lib.rs` provides a build-script helper for creating a Windows resource script from a template, filling in Rust compiler version/product metadata, invoking the Windows resource compiler, and returning the generated `.res` path.

## Important APIs and Data Structures

- `RESOURCE_TEMPLATE` embeds `rustc.rc.in` at compile time.
- `VersionInfoFileType` exposes `App` and `Dll` values matching Windows `VS_FIXEDFILEINFO` file types.
- `compile_windows_resource_file(file_stem, file_description, filetype)` is the public entry point.
- `write_resource_script_file` performs template substitution for description, file type, version quads, version strings, and product name.
- `product_name(channel)` appends a release-channel suffix unless the channel is stable.
- `ResourceVersion` stores four 16-bit version parts and formats them as a Windows comma-separated quad.
- `parse_version(version)` parses `major.minor.patch` into a `ResourceVersion` with build `0`.

## Control Flow

The public function creates `$OUT_DIR/resources`, chooses a resource compiler from `RUSTC_WINDOWS_RC` or `find_msvc_tools::find_tool(target_arch, "rc.exe")`, writes a `.rc` file by substituting environment-derived values into the template, invokes the compiler with `/fo <res_path> <rc_path>`, asserts success, asserts that the output exists, and returns the `.res` path. Template generation reads `CFG_VERSION`, `CFG_RELEASE_CHANNEL`, and `CFG_RELEASE`; the numeric version strips any suffix after `-` before parsing.

## Dependencies

The file depends on `std::{env, fs, path, process}`, the bundled `rustc.rc.in` template, Cargo/bootstrap environment variables, and `find-msvc-tools` for locating `rc.exe` when no explicit path is provided.

## Integration Points

Compiler build scripts call this crate to embed Windows file/product metadata in rustc binaries or DLLs. Cargo/linker integration is the caller's responsibility because this function intentionally does not emit Cargo directives. It integrates with bootstrap's `CFG_*` version variables and MSVC resource tooling.

## Risks

Several environment variables are unwrapped and will panic if missing (`OUT_DIR`, `CARGO_CFG_TARGET_ARCH`, `CFG_RELEASE_CHANNEL`, `CFG_RELEASE` unless only the descriptive version fallback is needed). Invalid version strings panic through `expect`. `rc.exe` failures are asserted rather than returned as recoverable errors. Template placeholder drift would produce malformed resources. Non-MSVC or cross builds need `RUSTC_WINDOWS_RC` or successful tool discovery.

## Test and Build Signals

Signals include Windows compiler builds producing `.res` files, build-script tests with stable/nightly/dev `CFG_RELEASE_CHANNEL` values, version parsing for `major.minor.patch-suffix`, and failure diagnostics when `rc.exe` is unavailable or exits nonzero.

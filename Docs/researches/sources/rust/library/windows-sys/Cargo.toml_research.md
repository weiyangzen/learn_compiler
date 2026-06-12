# Research: sources/rust/library/windows-sys/Cargo.toml

## Purpose
This manifest defines an intentionally empty in-tree replacement for `windows-sys` used by standard-library vendoring. It avoids pulling the real generated `windows-sys` crate when the only std dependency path is through `dlmalloc`, which std does not actually use on Windows.

## Important APIs/Data Structures
The package is named `windows-sys`, version `0.61.100`, edition `2024`. It declares placeholder features `Win32_Foundation`, `Win32_System_Memory`, `Win32_System_Threading`, and `Win32_System_SystemInformation` so dependent feature resolution can succeed.

## Control Flow
There is no runtime control flow. Cargo resolves this crate and its empty feature set in place of the real crate when the std workspace uses this manifest.

## Dependencies
The manifest has no dependencies. It depends only on Cargo feature resolution compatibility with crates that request the listed Windows feature names.

## Integration Points
The file integrates with std's vendored dependency graph and any dependency expecting `windows-sys` feature names. The companion `src/lib.rs` enforces that the crate should not actually be compiled.

## Risks
If a dependency starts genuinely compiling against `windows-sys`, this shim will fail at compile time. Feature drift with the real `windows-sys` crate can also break resolution if new requested features are not listed here.

## Test/Build Signals
The expected build signal is that standard-library dependency resolution succeeds without compiling this crate. A compile error from `windows-sys/src/lib.rs` indicates an unexpected dependency path began using the shim as real code.

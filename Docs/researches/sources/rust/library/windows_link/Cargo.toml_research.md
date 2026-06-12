# Research: sources/rust/library/windows_link/Cargo.toml

## Purpose
This manifest defines `windows-link`, a small std-only replacement for the real Windows linking helper crate used by generated Windows bindings.

## Important APIs/Data Structures
The package is named `windows-link`, version `0.0.0`, edition `2024`, with library tests, benches, and docs disabled. It exposes one feature, `windows_raw_dylib`, which switches macro expansion toward raw-dylib imports.

## Control Flow
There is no runtime control flow. Cargo uses the feature flag to conditionally compile macro definitions in `src/lib.rs`.

## Dependencies
The crate has no manifest dependencies. Its behavior relies on compiler support for raw-dylib linking and crate-local macro expansion.

## Integration Points
Generated Windows bindings in std use the crate's `link!` macro. The feature choice determines whether imports are emitted as raw-dylib links or through conventional import libraries.

## Risks
Because the version is a std-specific placeholder, external consumers should not rely on it. The feature must remain synchronized with callers that expect raw-dylib behavior.

## Test/Build Signals
Signals include Windows std builds with and without `windows_raw_dylib`, plus compile checks that generated bindings expand successfully. The disabled test/doc settings indicate validation is indirect through std builds rather than this crate's own test harness.

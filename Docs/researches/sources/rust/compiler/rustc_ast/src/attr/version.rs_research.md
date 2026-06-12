# Research: sources/rust/compiler/rustc_ast/src/attr/version.rs

## Purpose

`attr/version.rs` defines `RustcVersion`, a small version triple used by attribute/cfg infrastructure to represent the current compiler version or an environment-overridden version.

## Important APIs and Data Structures

- `RustcVersion { major, minor, patch }` stores a semantic version triple.
- `RustcVersion::CURRENT` is generated at compile time via `current_rustc_version!`.
- `RustcVersion::current_overridable()` returns a cached version, optionally overridden by `RUSTC_OVERRIDE_VERSION_STRING`.
- `parse_str` parses `major.minor.patch`, tolerates a missing patch as `0`, and ignores suffixes such as `-dev` or `-nightly`.
- `Display` formats the triple as `major.minor.patch`.

## Control Flow

`current_overridable` initializes a `OnceLock` on first use. It attempts to read `RUSTC_OVERRIDE_VERSION_STRING`, parses it if present and valid, and otherwise falls back to `CURRENT`. Parsing splits away suffixes, reads up to three dot-separated numeric components, and returns `None` for invalid major or minor components.

## Dependencies

The file uses `OnceLock` from the standard library, formatting traits, and rustc macros `current_rustc_version`, `Encodable`, `BlobDecodable`, and `StableHash`.

## Integration Points

`CfgEntry::Version` stores `Option<RustcVersion>` for cfg/version attribute handling. The environment override enables testing and tooling scenarios that need to simulate a different compiler version without rebuilding rustc.

## Risks

The override is cached process-wide after first access; changing the environment variable later in the same process has no effect. `parse_str` is private and tolerant of suffixes but not arbitrary semver metadata beyond discarding text after the first hyphen. Invalid overrides silently fall back to the compiled version.

## Test and Build Signals

Build-time macro expansion validates the compiled current version. Unit or UI tests can exercise override parsing by setting `RUSTC_OVERRIDE_VERSION_STRING` before first use in a fresh process and checking formatting and cfg behavior.

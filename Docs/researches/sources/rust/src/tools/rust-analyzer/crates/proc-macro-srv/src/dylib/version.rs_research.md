# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/dylib/version.rs

## Purpose

Reads rustc version metadata from a proc-macro dylib's `.rustc` section so the loader can reject ABI-incompatible libraries.

## Important APIs and Data Structures

Important APIs are `RustCInfo`, `read_dylib_info`, `read_version`, and private `read_section`. The parser extracts semantic version tuple, channel, optional commit/date, and the original rustc version string.

## Control Flow

`read_dylib_info` calls `read_version`, checks the leading `rustc` tag, parses the version/channel and optional commit/date. `read_version` locates `.rustc`, validates metadata magic, supports metadata versions 8, 9, and 10, skips fixed header bytes, reads the version-string length, and decodes UTF-8.

## Dependencies

Depends on `object::read::{Object, ObjectSection}`, std IO, and the dylib bytes parsed earlier in `dylib.rs`.

## Integration Points

`dylib::ProcMacroLibrary::open` uses `read_dylib_info` before dynamic loading and compares the version string to `crate::RUSTC_VERSION_STRING`.

## Risks

The parser is tightly coupled to rustc metadata layout and supports only known metadata versions. Malformed or truncated sections return invalid-data errors; future rustc layout changes require parser updates.

## Test and Build Signals

Contains `test_version_check`, which parses the fixture dylib and asserts its version string equals the server build's `RUSTC_VERSION_STRING`.

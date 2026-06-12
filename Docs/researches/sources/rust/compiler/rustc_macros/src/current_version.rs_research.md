# Research: sources/rust/compiler/rustc_macros/src/current_version.rs

## Purpose

`current_version.rs` implements the `current_rustc_version!` proc macro helper. It reads the compiler release string from `CFG_RELEASE` and emits a `RustcVersion` literal for use in rustc code.

## Important APIs and Data Structures

- `current_version` is the macro entry point called from `lib.rs`.
- `RustcVersion { major, minor, patch }` stores parsed numeric components.
- `RustcVersion::parse_cfg_release` reads `proc_macro::tracked::env_var`.
- `RustcVersion::parse_str` accepts strings like `1.75.0`, defaulting missing patch to `0` and ignoring suffixes after `-`.

## Control Flow

The macro ignores token input, reads `CFG_RELEASE`, parses version components, and emits `Self { major, minor, patch }` on success. On missing or malformed environment values, it creates a compile error at call site with the environment-variable context.

## Dependencies

It depends on proc-macro tracked environment access, `proc_macro2::Span`, `quote`, and `syn::Error` for compile-error emission.

## Integration Points

The exported `current_rustc_version!` macro in `rustc_macros::lib` is used where rustc wants a compile-time `rustc_session::RustcVersion` value without duplicating release parsing.

## Risks

The generated token uses `Self`, so call sites must be in a context where `Self { major, minor, patch }` has the intended type. `CFG_RELEASE` formatting changes can break parsing. Suffix stripping is intentionally simple and assumes semver-like prefixes.

## Test and Build Signals

Signals include proc-macro expansion under release strings with and without suffixes, missing `CFG_RELEASE` compile errors, malformed version compile errors, and rebuilds when `CFG_RELEASE` changes due to tracked environment access.

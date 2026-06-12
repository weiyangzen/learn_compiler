# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/owned_cow.rs

## Purpose
This helper detects `Cow<'_, OwnedType>` forms where the borrowed form is more flexible, such as `Cow<'_, String>` instead of `Cow<'_, str>`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, qpath, def_id) -> bool`. The internal `replacement` function maps known owned types to borrowed replacements: `String` to `str`, `Vec<T>` to `[T]`, `CString` to `CStr`, `OsString` to `OsStr`, and `PathBuf` to `Path`.

## Control Flow
The helper verifies the type path is `Cow`, extracts the second generic argument, asks `replacement` for a target span and replacement text, and emits a suggestion on the owned type argument span.

## Dependencies
It uses diagnostic items, lang items, no-std detection for `CStr` paths, source snippets for `Vec<T>`, and Clippy suggestion diagnostics.

## Integration Points
`types/mod.rs` calls this helper both for non-body path types with the full type-changing lint set and for body path types where this lint is still considered useful.

## Risks
The replacement set is intentionally hard-coded and may miss custom `ToOwned` types. Suggestions are unspecified because API differences between owned and borrowed forms can be real, especially for `CString`/`CStr`.

## Test/Build Signals
Tests should cover all recognized owned types, no-std `CString`, `Vec<T>` snippet failure, unrecognized `Cow` arguments, and body/local path contexts. Build risk relates to diagnostic item names and HIR generic argument shapes.

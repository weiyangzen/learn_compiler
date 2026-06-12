# Research: sources/rust-clippy/clippy_lints/src/types/owned_cow.rs

## Purpose
Implements `OWNED_COW`, detecting `Cow<'_, Owned>` where the borrowed form is more general.

## Important APIs/Data Structures
`check` recognizes `Cow` generic arguments; `replacement` maps owned types to borrowed replacements.

## Control Flow
The check resolves a `Cow` path, extracts the second generic type argument, asks `replacement` for known conversions (`String` to `str`, `Vec<T>` to `[T]`, `CString` to `CStr`, `OsString` to `OsStr`, `PathBuf` to `Path`), and emits a suggestion on the owned type span.

## Dependencies
Uses diagnostic/lang item lookup, HIR generic args, snippets, `is_no_std_crate`, and `span_lint_and_sugg`.

## Integration Points
Called by `types/mod.rs` for path types, including a fallback nested path branch where other type-change lints are not evaluated.

## Risks
Known-type only mapping misses custom `ToOwned` pairs. Applicability is unspecified because API compatibility and method availability can differ between owned and borrowed forms.

## Test/Build Signals
Test all known replacements, no-std `CStr`, generic `Vec<T>` snippets, custom types, nested Cows, and public API gating.

# Research: sources/rust/src/librustdoc/doctest/extracted.rs

## Purpose
This file implements JSON extraction for doctests when rustdoc is asked to output doctest data instead of running tests. It converts scraped doctests into a stable serialized structure containing original code, wrapped code, attributes, file/line/name metadata, and a format version.

## Important APIs/data structures
- `FORMAT_VERSION` is the serialized schema version, currently `2`.
- `ExtractedDocTests` owns `format_version` and a vector of `ExtractedDocTest`.
- `add_test` derives edition from `RustdocOptions`; `add_test_with_edition` is test-friendly and accepts an edition directly.
- Serialized structures include `WrapperInfo`, `DocTest`, `ExtractedDocTest`, local `Ignore`, and local serializable `LangString`.

## Control flow
For each `ScrapedDocTest`, extraction rebuilds a `DocTestBuilder`, generates a unique doctest wrapper with crate context, and converts the result into JSON-friendly fields. Valid syntax yields `DocTest` with crate-level code, core code, and optional wrapper metadata. Syntax errors preserve the original code and set `doctest_code` to `None`.

## Dependencies
The file depends on `serde::Serialize`, `rustc_span` file/edition display, doctest wrapping from `make.rs`, scraped/global options from `doctest.rs`, rustdoc `Options`, and markdown `LangString`/`Ignore`.

## Integration points
`doctest::run` uses `ExtractedDocTests` when `OutputFormat::Doctest` is selected and serializes it to stdout. Unit tests in `doctest/tests.rs` inspect `doctests()` under `#[cfg(test)]` to validate wrapper and syntax-error behavior.

## Risks
Schema changes require incrementing `FORMAT_VERSION`; consumers are expected to assert compatible versions. Extraction reuses wrapper generation, so behavior must stay aligned with actual doctest execution. Syntax-error handling deliberately returns partial data rather than failing extraction, which consumers must handle.

## Test/build signals
`doctest/tests.rs` contains tests for `wrapper: None` when a doctest has `main`, `doctest_code: None` on syntax errors, and `wrapper: Some` for wrapped snippets. Serialization builds are also a signal because all exposed JSON fields must remain `Serialize`.

# Research: sources/rustfmt/src/formatting/generated.rs

## Purpose

This helper detects generated source files so the high-level formatter can skip them unless configured otherwise. Detection is based on an `@generated` marker near the top of the original source text.

## Important APIs and Data Structures

- `is_generated_file(original_snippet: &str, config: &Config) -> bool` scans the first `config.generated_marker_line_search_limit()` lines and returns true if any contain `@generated`.

## Control Flow

The function iterates through source lines, limits the scan to the configured number of leading lines, and checks each line with `contains("@generated")`.

## Dependencies

The file depends only on `crate::Config`.

## Integration Points

`formatting.rs` calls this helper from `should_skip_module` when input is not stdin and `format_generated_files` is disabled. It uses the original source snippet from the parse session, not the formatted output.

## Risks

The marker check is simple substring matching, so it can match comments, strings, or any other text within the scan window. Files with generated markers below the configured search limit will not be detected. Conversely, a non-generated file mentioning `@generated` near the top will be skipped.

## Test and Build Signals

There are no local tests. Coverage is expected through formatting integration tests or config tests for generated-file handling. Build impact is low because the API is tiny and private to the `formatting` module.

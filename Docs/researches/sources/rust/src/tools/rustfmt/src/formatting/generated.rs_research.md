# Research: sources/rust/src/tools/rustfmt/src/formatting/generated.rs

## Purpose

This file implements generated-file detection for rustfmt. It checks the beginning of a source file for an `@generated` marker so the main formatting pipeline can skip generated sources unless configured otherwise.

## Important APIs/Data Structures

- `is_generated_file(original_snippet: &str, config: &Config) -> bool`: returns true when any line within the configured search limit contains `@generated`.

## Control Flow

The function iterates over `original_snippet.lines()`, limits the scan to `config.generated_marker_line_search_limit()`, and checks each line with `contains("@generated")`.

## Dependencies

The only dependency is `crate::Config`, used to read the line-search limit.

## Integration Points

`formatting.rs` calls this function from `should_skip_module` when input is not stdin and `format_generated_files` is disabled. It participates in module-level skip filtering before `FmtVisitor` formats files.

## Risks

- Detection is substring-based and can match comments, strings, or unrelated text containing `@generated`.
- Only the beginning of the file is scanned; generated markers beyond the configured limit are ignored.
- Stdin-generated-file behavior is explicitly not handled by the current caller.

## Test/Build Signals

There are no local tests in this file. Coverage should come from formatting pipeline tests around `format_generated_files` and `generated_marker_line_search_limit`.

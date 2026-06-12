# Research: sources/rust/src/tools/tidy/src/alphabetical.rs

## Purpose

This tidy check enforces alphabetical ordering inside source sections marked by `tidy-alphabetical-start` and `tidy-alphabetical-end`, with optional `--bless` support to rewrite sections.

## Important APIs and Data Structures

Important APIs are `check`, `check_lines`, `sort_section`, `version_sort`, `sub_find`, marker constants, and helper functions for indentation, comments, numeric prefixes, and closing brackets. `Item` inside `sort_section` carries full text plus trimmed comparison text.

## Control Flow

`check` walks the tree while skipping filtered directories and the checker's own files. `check_lines` scans for marker pairs, reports malformed marker ordering, extracts the marked section, sorts it, reports the first differing line, or rewrites the file atomically when blessing is enabled.

## Dependencies

Dependencies are `crate::walk`, `crate::diagnostics`, `tempfile`, filesystem copying/seeking/writing, and standard string/range handling. It relies on tidy diagnostics for path-scoped errors.

## Integration Points

It integrates with many Rust source allowlists that include marker comments, including dependency policy lists. The version-aware sort makes numeric substrings sort by numeric value with string tie-breaks.

## Risks

Risks include line-number edge cases for malformed markers, unintentionally merging multi-line entries based on indentation, and bless-mode file replacement bugs. The checker also purposely skips itself and its tests to avoid self-referential enforcement.

## Test and Build Signals

Signals are the unit tests in `alphabetical/tests.rs`, `x.py test tidy`, and bless smoke tests that verify rewritten output.

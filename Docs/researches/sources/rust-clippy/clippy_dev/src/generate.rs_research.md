# Research: sources/rust-clippy/clippy_dev/src/generate.rs

## Purpose
This file generates Clippy lint metadata files and sorted lint source regions. It centralizes text generation for lint registration, deprecated/renamed lint tests, README counts, changelog links, module declarations, and lint-pass macro formatting.

## Important APIs/data structures
Core APIs are `LintData::gen_decls`, `LintPass::gen_mac`, and `gen_sorted_lints_file`. Supporting helpers include `write_comment_lines`, `write_list`, and `ListFmt`. Constants define generated-file headers and documentation link roots.

## Control flow
`gen_decls` sorts lint data, partitions active/deprecated/renamed lints, updates changelog and README regions, rewrites `deprecated_lints.rs`, regenerates UI tests for deprecated and renamed lints, and rewrites each lint crate's module and declared-lint lists. `gen_sorted_lints_file` sorts declaration and lint-pass ranges, copies untouched text, and emits sorted blocks.

## Dependencies
It depends on parser ranges from `parse.rs`, `Cursor` for locating deprecated-lint declarations, `FileUpdater`, `update_text_region_fn`, `itertools`, and stable marker comments in target files.

## Integration points
Called by `cargo dev update_lints`, `fmt`, `new_lint`, and edit commands. Its output feeds Clippy registration and UI tests.

## Risks
Generation is marker- and macro-shape-sensitive. Incorrect parser ranges can duplicate, drop, or reorder source unexpectedly.

## Test/build signals
`cargo dev update_lints --check`, `cargo dev fmt --check`, and UI tests for deprecated/renamed lint diagnostics validate this generator's output.

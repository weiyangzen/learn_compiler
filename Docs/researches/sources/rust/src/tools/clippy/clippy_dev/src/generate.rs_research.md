# Research: sources/rust/src/tools/clippy/clippy_dev/src/generate.rs

## Purpose

`generate.rs` produces generated Clippy lint metadata files and sorted lint declaration regions. It backs `cargo dev update_lints` and part of `cargo dev fmt`.

## Important APIs and Data Structures

Key APIs are `LintData::gen_decls`, `LintPass::gen_mac`, `gen_sorted_lints_file`, `write_comment_lines`, `write_list`, and the `ListFmt` enum. Constants include `GENERATED_FILE_COMMENT` and `DOCS_LINK`.

## Control Flow

`gen_decls` sorts lints, updates changelog link references, rounded lint counts in README/book README, deprecated and renamed lint files, generated UI tests for deprecated/renamed lints, lint module declarations, and `declared_lints.rs`. `gen_sorted_lints_file` gathers declaration ranges, sorts lint declarations and pass macros, and rewrites the source while preserving surrounding non-generated text.

## Dependencies

The module depends on parser data structures (`Lint`, `LintData`, `LintPass`, `VecBuf`), `FileUpdater`, `UpdateMode`, `UpdateStatus`, text-region update helpers, `Cursor`, `itertools`, and standard string/path formatting.

## Integration Points

`main.rs` triggers this through `parse_lint_decls().gen_decls` for `update_lints`; `fmt.rs` uses `gen_sorted_lints_file` for source ordering. The generated outputs are consumed by Clippy builds, docs, tests, and changelog checks.

## Risks

Generated-region markers are hard contracts; moving or editing them can break updates. The code contains a duplicated `cursor.find_ident("declare_with_version").is_some()` condition, which is likely harmless but suspicious. Incorrect range handling can reorder or drop lint declarations.

## Test and Build Signals

Signals include `cargo dev update_lints --check` passing, generated files matching source declarations, deprecated/renamed UI tests compiling, and Clippy lint stores registering the expected active lint set.

# Research: sources/rust-clippy/clippy_dev/src/parse.rs

## Purpose
This file parses lint declarations, lint-pass macros, and deprecated/renamed lint tables from Clippy source files. It provides arena-backed data used by formatting, generation, and lint-edit commands.

## Important APIs/data structures
Core types are `ParseCxImpl`, `ParseCx`, `StrBuf`, `VecBuf`, `LintTool`, `LintName`, `ActiveLint`, `DeprecatedLint`, `RenamedLint`, `Lint`, `LintPassMac`, `LintPass`, and `LintData`. Public entry `new_parse_cx` creates a scoped arena context. `LintData::split_by_lint_file` groups active lint ranges and pass ranges by path.

## Control flow
`parse_lint_decls` walks top-level `clippy_lints*` crates, parses each Rust file, records lint declarations and lint-pass macros, then reads `clippy_lints/src/deprecated_lints.rs`. `parse_lint_src_file` token-matches `declare_clippy_lint!`, `declare_lint_pass!`, and `impl_lint_pass!` forms. Deprecated/renamed parsing decodes string literals and validates `clippy::` prefixes where required.

## Dependencies
It depends on `cursor.rs`, `rustc_arena`, `FxHashMap`, `rustc_literal_escaper`, filesystem walking helpers, and exact macro syntax.

## Integration points
Used by `fmt`, `generate`, `edit_lints`, and `new_lint` follow-up generation.

## Risks
The parser is intentionally lightweight and macro-shape-sensitive. Assertions enforce uniqueness and expected table layout, so malformed source can panic.

## Test/build signals
`cargo dev update_lints --check` and `cargo dev fmt --check` exercise parser correctness against the source tree.

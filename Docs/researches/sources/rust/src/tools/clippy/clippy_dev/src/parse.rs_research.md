# Research: sources/rust/src/tools/clippy/clippy_dev/src/parse.rs

## Purpose
This file implements Clippy developer tooling for discovering lint declarations and lint-pass declarations from Clippy lint crates. It scans `clippy_lints*` source trees, token-parses macro invocations, and merges active, deprecated, and renamed lint metadata into `LintData`.

## Important APIs/Data Structures
Key entry points are `new_parse_cx` and `ParseCxImpl::parse_lint_decls`. `StrBuf` and `VecBuf<T>` are reusable temporary buffers backed by a `DroplessArena` for stable `&str` and slice allocation. `LintTool`, `LintName`, `ActiveLint`, `DeprecatedLint`, `RenamedLint`, `Lint`, `LintPassMac`, `LintPass`, and `LintData` model the parsed lint inventory. `LintData::split_by_lint_file` groups active lints and lint passes by source path.

## Control Flow
`parse_lint_decls` walks top-level lint crate directories, derives Rust module names from `.rs` paths, and calls `parse_lint_src_file`. That parser uses `Cursor` token patterns to recognize `declare_clippy_lint!`, `declare_lint_pass!`, and `impl_lint_pass!`, recording spans and lint lists. It then calls `read_deprecated_lints`, which parses the deprecated/renamed lint tables in `clippy_lints/src/deprecated_lints.rs`.

## Dependencies
It depends on `cursor.rs`, `rustc_arena`, `rustc_data_structures::fx::FxHashMap`, `rustc_literal_escaper`, filesystem APIs, and local utilities such as `File`, `expect_action`, `walk_dir_no_dot_or_target`, and `slice_groups_mut`.

## Integration Points
The resulting metadata is consumed by other `clippy_dev` commands that update generated lint lists, docs, and validation output. The parser assumes execution from the Clippy repository root.

## Risks
The parser is macro-shape-sensitive rather than a full Rust parser. Macro formatting changes, renamed deprecated-lint tables, non-UTF-8 paths, or duplicate lint names can panic or silently skip data. It also has a hard-coded deprecated lint file path.

## Test/Build Signals
Build signals come from compiling `clippy_dev` and running metadata/update commands that call `parse_lint_decls`. Good validation should compare generated lint data against checked-in metadata and include cases for active, deprecated, renamed, empty-pass, and lifetime-bearing pass declarations.

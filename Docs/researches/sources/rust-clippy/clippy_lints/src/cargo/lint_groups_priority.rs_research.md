# Research: sources/rust-clippy/clippy_lints/src/cargo/lint_groups_priority.rs

## Purpose

`cargo/lint_groups_priority.rs` implements `LINT_GROUPS_PRIORITY`, checking Cargo.toml lint tables where lint groups and individual lints share the same priority but have conflicting levels.

## Important APIs/Data Structures

Important types are `LintConfig`, which records TOML span, lint level, and optional priority, and `LintTbls`, which holds optional rust and clippy lint tables. Helpers include `toml_span`, `check_table`, and `get_lint_tbls`; public entry is `check(cx)`.

## Control Flow

`check` loads `Cargo.toml`, parses it as a TOML deserializer table, builds sets of known rustc and Clippy lint group names from the lint store, and checks package-level and workspace-level `[lints]` tables. `check_table` separates group entries from individual lint entries, then warns when a group has the same effective priority as a later lint with a different level, noting Cargo ignores table order and suggesting a lower explicit group priority.

## Dependencies

Dependencies include Clippy diagnostics, rustc lint store access, rustc source-map files/spans, `toml::de` spanned values, `FxHashSet`, and filesystem path loading for `Cargo.toml`.

## Integration Points

This cargo lint uses source-map integration to attach diagnostics to manifest spans, unlike other cargo metadata lints that use `DUMMY_SP`.

## Risks

Risks include TOML parsing drift, source-map span calculation, and exact Cargo semantics for lint priority. Unknown lint-group names are treated as individual lint names unless present in the rustc or Clippy group sets.

## Test/Build Signals

Build signals are successful TOML parser and rustc lint-store API use. Tests should cover package and workspace lint tables, implicit priority zero, explicit priority conflicts, non-conflicting priorities, unknown groups, and span accuracy in Cargo.toml.

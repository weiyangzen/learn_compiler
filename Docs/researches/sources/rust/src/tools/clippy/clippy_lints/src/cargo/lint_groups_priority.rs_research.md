# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/lint_groups_priority.rs

## Purpose
This file implements the `LINT_GROUPS_PRIORITY` Cargo lint. It detects `[lints.clippy]` entries where a lint group and an individual lint with different levels share the same priority, making manifest ordering ineffective.

## Important APIs/data structures
`LintConfig` stores a TOML span range, lint level string, and optional priority. `toml_span` maps TOML byte ranges into rustc `Span`s for the manifest source file. `check_table` separates known lint groups from individual lints and emits diagnostics with multipart suggestions.

## Control flow
The checker locates the manifest source, parses TOML using `toml::de` spanned values, and extracts relevant lint tables. For each table, it parses string and inline-table configurations, ignoring `warnings`. It compares group configs against later individual lint configs with the same effective priority and different levels. When conflict is found, it suggests giving the group an explicit lower priority.

## Dependencies
It depends on `toml` spanned deserialization, rustc source-map types, the unerased lint store for known lint groups, `FxHashSet`, and Clippy diagnostics.

## Integration points
`cargo/mod.rs` calls `lint_groups_priority::check(cx)` unconditionally during crate checking, separate from `cargo_metadata` because this lint needs source spans from the manifest.

## Risks
The known-problems note in the parent lint says workspace-inherited lint tables are not checked. TOML parsing or source-map failures can prevent precise diagnostics. Priority defaults and string/table config parsing need to stay aligned with Cargo manifest semantics.

## Test/build signals
Tests should cover string and table forms, implicit priority zero, explicit priority suggestions, different levels, same levels, `warnings`, malformed entries, and workspace inheritance limitations. Build signals include compatibility with the `toml::de` internals used here.

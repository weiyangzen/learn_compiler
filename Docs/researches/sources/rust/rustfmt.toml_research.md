# Research: sources/rust/rustfmt.toml

## Purpose
This file defines repository-wide rustfmt behavior for the Rust source tree while excluding generated, vendored, sensitive, or syntax-error-heavy areas.

## Important APIs/Data Structures
Key settings include `style_edition = "2024"`, `use_small_heuristics = "Max"`, `merge_derives = false`, `group_imports = "StdExternalCrate"`, `imports_granularity = "Module"`, and `use_field_init_shorthand = true`. The `ignore` array lists build directories, vendored trees, submodules, generated files, and test suites with layout-sensitive or invalid Rust.

## Control Flow
Rustfmt automatically discovers this file and applies the settings to formatted files. Paths matching `ignore` entries are skipped.

## Dependencies
The file depends on rustfmt's configuration schema and gitignore-like ignore pattern handling. It assumes the ignored submodule/generated paths stay valid.

## Integration Points
It integrates with developer `cargo fmt` runs, CI formatting checks, and repository style conventions. The ignore list protects tests where comments, whitespace, or deliberately invalid syntax are semantically important.

## Risks
Removing ignore entries can rewrite tests or vendored code in ways that break expected output. Adding new generated or external code without updating `ignore` can create noisy formatting churn. Some options require rustfmt support for the configured style edition.

## Test/Build Signals
Signals include successful rustfmt/tidy formatting checks and absence of unintended diffs in ignored suites. Formatting failures generally indicate either changed style expectations or files that should be added to `ignore`.

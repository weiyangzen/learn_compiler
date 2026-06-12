# Research: sources/rust/src/tools/tidy/src/rustdoc_gui_tests.rs

## Purpose

`rustdoc_gui_tests.rs` requires every rustdoc GUI `.goml` test to start with a short descriptive comment.

## Important APIs and Data Structures

The public API is `check(path, tidy_ctx)`. It walks `tests/rustdoc-gui` and filters for files with the `.goml` extension.

## Control Flow

For each `.goml` file, the check reads lines from the start. If the first relevant line does not start with `// `, it reports an error. Lines whose trimmed comment content starts with `// tidy-` are ignored so tidy directives do not count as descriptions. The first non-tidy `// ` comment satisfies the check.

## Dependencies

It depends on `crate::walk::walk`, diagnostics, and the GOML rustdoc GUI test directory convention.

## Integration Points

`main.rs` runs this check with the tests path. It integrates with rustdoc GUI test authoring policy rather than compiletest execution itself.

## Risks

The check only validates presence of a leading comment, not the quality or uniqueness of the description. Blank lines before the description fail because the scanner reports on the first nonmatching line.

## Test and Build Signals

`x test tidy` reports `.goml` files that do not start with a suitable `// ` description comment.

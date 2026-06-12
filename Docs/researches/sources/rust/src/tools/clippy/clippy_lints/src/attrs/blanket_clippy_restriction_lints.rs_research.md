# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/blanket_clippy_restriction_lints.rs

## Purpose
This helper warns when the entire `clippy::restriction` lint group is enabled, either in attributes or on the command line.

## Important APIs/Data Structures
`check(cx, name, items)` scans attribute lint lists. `check_command_line(cx)` scans `cx.sess().opts.lint_opts`. Both emit `BLANKET_CLIPPY_RESTRICTION_LINTS`.

## Control Flow
For attributes, it ignores `allow` and warns when any lint item resolves to `clippy::restriction`. For command-line options, it warns when `clippy::restriction` is configured above `Allow`, adding a note with the relevant command-line level.

## Dependencies
It depends on parent constants, `attrs::utils::extract_clippy_lint`, Clippy diagnostics, rustc lint `Level`, `EarlyContext`, and symbols.

## Integration Points
`attrs/mod.rs` runs `check_command_line` at crate level and `check` for lint-level attributes.

## Risks
It relies on metadata parsing from `extract_clippy_lint` and on command-line lint option names remaining string-compatible. It intentionally allows `allow(clippy::restriction)`.

## Test/Build Signals
Tests should cover attribute `warn/deny/forbid`, `allow`, command-line levels, and non-Clippy restriction-like names.

# Research: sources/rust-clippy/clippy_lints/src/attrs/blanket_clippy_restriction_lints.rs

## Purpose
This file implements checks for enabling the entire `clippy::restriction` group, warning that restriction lints should be selected individually.

## Important APIs/data structures
Functions are `check(cx, name, items)` for attributes and `check_command_line(cx)` for CLI lint options. It uses `extract_clippy_lint`, `Level`, `DUMMY_SP`, and parent lint `BLANKET_CLIPPY_RESTRICTION_LINTS`.

## Control flow
Attribute checking scans meta items and lints if a non-allow attribute targets `clippy::restriction`. Command-line checking scans `sess().opts.lint_opts` and lints when `clippy::restriction` is set above allow, adding a note with the originating flag.

## Dependencies
It depends on rustc lint options, early context session data, and attrs utility extraction.

## Integration points
The parent attrs lint pass can invoke it both during attribute visitation and once for command-line options.

## Risks
The attribute path handling depends on `extract_clippy_lint`; command-line diagnostics use `DUMMY_SP` because there is no source span.

## Test/build signals
UI tests should cover crate attributes and compile flags such as `-W clippy::restriction`.

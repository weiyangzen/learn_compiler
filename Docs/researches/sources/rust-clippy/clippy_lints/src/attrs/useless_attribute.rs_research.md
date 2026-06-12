# Research: sources/rust-clippy/clippy_lints/src/attrs/useless_attribute.rs

## Purpose

`useless_attribute.rs` implements `USELESS_ATTRIBUTE`, detecting lint-level attributes attached to `use` or `extern crate` items where they usually cannot affect intended code.

## Important APIs/Data Structures

The module entry is `check(cx, item, attrs)`. It relies on `utils::is_lint_level`, `utils::is_word`, and `utils::namespace_and_lint` to interpret lint paths. It has explicit allowlists for import-related rustc and Clippy lints.

## Control Flow

`check` skips external macro spans, determines whether `#[macro_use]` permits `unused_imports` on `extern crate`, and scans lint-level attribute lists. Allowed lints for `use` and `extern crate` return without warning. Otherwise it lints the first source line and suggests changing `#[` to `#![` when the user likely intended a crate-level lint.

## Dependencies

Dependencies include the parent lint constant, `attrs::utils`, Clippy diagnostics and source helpers, rustc AST item and attribute types, lint context APIs, and Clippy symbols.

## Integration Points

The file is invoked from `PostExpansionEarlyAttributes::check_item` only for `extern crate` and `use` items. It is a narrow correctness lint within the attributes pass.

## Risks

The main risk is allowlist accuracy. As rustc or Clippy gains import-specific lints, this file must be updated to avoid false positives. The suggested crate-level conversion is maybe incorrect.

## Test/Build Signals

Build signals are successful use of current rustc AST item variants and symbols. Tests should cover allowed import lints, disallowed lints, `#[macro_use] extern crate`, external macro spans, and first-line replacement behavior.

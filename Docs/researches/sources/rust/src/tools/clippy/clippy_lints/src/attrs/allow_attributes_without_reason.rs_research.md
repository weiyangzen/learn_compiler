# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/allow_attributes_without_reason.rs

## Purpose
This helper checks `allow` and `expect` attributes for a trailing `reason = ".."` argument.

## Important APIs/Data Structures
`check(cx, name, items, attr)` examines the parsed `MetaItemInner` list and parent `Attribute`. The lint constant comes from the parent module.

## Control Flow
The function first accepts attributes whose last nested item is a name-value `reason`. It skips external macro and proc-macro attributes. Otherwise it emits a diagnostic stating that the lint-level attribute lacks a reason and suggests adding one.

## Dependencies
It depends on Clippy diagnostics/proc-macro filtering, rustc AST meta item types, lint context, and symbol APIs.

## Integration Points
`attrs/mod.rs` invokes it for `allow` and `expect` attributes when the configured MSRV supports lint reasons.

## Risks
It only recognizes `reason` as the last item, matching the expected lint reason syntax. Attribute formatting or future syntax extensions could require updates.

## Test/Build Signals
Tests should cover `allow`, `expect`, valid trailing reasons, misplaced reasons, macro-generated attributes, and parent MSRV behavior.

# Research: sources/rust-clippy/clippy_lints/src/attrs/allow_attributes_without_reason.rs

## Purpose
This file checks lint-level attributes for a required trailing `reason = "..."` argument.

## Important APIs/data structures
`check(cx, name, items, attr)` receives the attribute name, parsed `MetaItemInner` list, and original `Attribute`. It uses `MetaItemKind::NameValue`, `sym::reason`, and `span_lint_and_then`.

## Control flow
The function returns if the last meta item is `reason = ...`, returns for external/proc-macro attributes, and otherwise emits a diagnostic suggesting adding a reason argument.

## Dependencies
It depends on the parent attrs module exposing `ALLOW_ATTRIBUTES_WITHOUT_REASON` and `Attribute`, plus rustc AST meta item parsing.

## Integration points
Called by the attrs lint dispatcher for allow/expect-style attributes that should carry reasons.

## Risks
Only the last item is accepted as the reason; differently ordered reason fields are treated as missing.

## Test/build signals
UI tests should cover attributes with and without trailing reasons, macro exclusions, and multiple lint names.

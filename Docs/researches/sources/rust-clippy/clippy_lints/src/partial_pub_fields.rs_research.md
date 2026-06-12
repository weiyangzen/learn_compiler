# Research: sources/rust-clippy/clippy_lints/src/partial_pub_fields.rs

## Purpose
Restricts structs where only some fields are public.

## Important APIs/Data Structures
Defines `PARTIAL_PUB_FIELDS` and an early lint pass `PartialPubFields`.

## Control Flow
`check_item` only processes struct items. It compares each field's visibility to the first field and emits once when mixed public/private usage is found.

## Dependencies
Uses rustc AST `ItemKind::Struct`, field visibility, `EarlyContext`, and `span_lint_and_then`.

## Integration Points
Runs as an early lint, before type checking.

## Risks
The first field determines the suggested direction, so diagnostics are simple and intentionally policy-oriented.

## Test/Build Signals
Tests should cover all-public, all-private, mixed starting-public, mixed starting-private, empty structs, and tuple/unit struct handling if applicable.

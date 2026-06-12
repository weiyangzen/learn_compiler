# Research: sources/rust/src/tools/clippy/clippy_lints/src/partial_pub_fields.rs

## Purpose

Implements a restriction lint requiring structs to be consistently all-public or all-private in their fields.

## Important APIs/Data Structures

`PartialPubFields` is an `EarlyLintPass`. `check_item` inspects AST struct items and field visibilities.

## Control Flow

For each struct, the pass reads the first field to establish whether the struct appears all-public or all-private, then scans remaining fields. On the first mismatch it emits PARTIAL_PUB_FIELDS with a help message suggesting the opposite visibility.

## Dependencies

Depends on rustc AST `ItemKind::Struct`, field visibility kinds, early lint context, and diagnostics.

## Integration Points

Standalone early pass. It operates before type checking because only syntactic visibility is needed.

## Risks

The first field determines the expected style, so the help message is local to the first inconsistent field. Empty structs are skipped.

## Test/Build Signals

Signals include UI tests for mixed visibility structs, all-public/all-private structs, empty structs, tuple/unit structs if applicable, and help text.

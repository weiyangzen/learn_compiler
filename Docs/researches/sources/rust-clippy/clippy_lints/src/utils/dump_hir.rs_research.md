# Research: sources/rust-clippy/clippy_lints/src/utils/dump_hir.rs

## Purpose

`utils/dump_hir.rs` implements the internal `DumpHir` utility pass. It prints debug-formatted HIR nodes annotated with `#[clippy::dump]`.

## Important APIs and Data Structures

- `DumpHir` is a late pass declared without lint diagnostics.
- `has_attr()` checks for the built-in `clippy::dump` attribute on a HIR ID.
- Hooks cover items, expressions, statements, trait items, and impl items.

## Control Flow

Each hook checks whether the current node has the dump attribute and prints `{node:#?}` when present. Statement handling avoids duplicate output when the statement's expression already carries the attribute.

## Dependencies

The file depends on Clippy built-in attribute lookup, rustc HIR node types, late lint context, lint context access to sessions, and stdout printing.

## Integration Points

This pass is a developer tool for inspecting HIR while authoring or debugging lints. It integrates with Clippy's custom tool attributes and late traversal.

## Risks

Output is debug-format HIR and can change whenever rustc HIR changes. It is not meant for stable user-facing output. Attribute placement may print large nodes and noisy data.

## Test and Build Signals

Tests can validate that annotated node categories print once and unannotated nodes do not. Build signals mainly come from HIR debug type availability and hook signature stability.

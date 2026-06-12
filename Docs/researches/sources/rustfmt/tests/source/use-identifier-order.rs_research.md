# Research: sources/rustfmt/tests/source/use-identifier-order.rs

## Purpose

This fixture tests baseline import identifier ordering for Rust 2021 style rules.

## Important APIs and Data Structures

Important configuration comments set `rustfmt-edition: 2021`, `rustfmt-style_edition: 2021`, and `rustfmt-reorder_imports: true`. The `use` groups contain mixed case, underscores, digits, and camel-case names.

## Control Flow

Rustfmt parses each braced import list, computes sort order for identifiers, rewrites spacing, and wraps the longer list to fit configured width.

## Dependencies

It depends on import tree parsing, rustfmt's identifier comparator, and style-edition handling.

## Integration Points

The file integrates with the import-reordering test corpus and acts as the control case for mixed-edition import-order behavior.

## Risks

Risks include non-deterministic ordering across platforms, regressions in underscore or digit ordering, and behavior drift when style-edition defaults change.

## Test and Build Signals

Signals are source-to-target rustfmt fixture diffs for reordered imports.

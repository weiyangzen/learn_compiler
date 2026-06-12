# Research: sources/rustfmt/tests/source/use-identifier-order-mixed-edition.rs

## Purpose

This fixture tests import reordering when the crate edition is 2024 but rustfmt style edition is pinned to 2021.

## Important APIs and Data Structures

Important configuration comments set `rustfmt-edition: 2024`, `rustfmt-style_edition: 2021`, and `rustfmt-reorder_imports: true`. The imports mix uppercase, lowercase, screaming-case, underscore-prefixed, numeric-suffixed, and camel-case identifiers.

## Control Flow

Rustfmt reads the style-edition override, sorts grouped `use a::{...}` lists according to the configured 2021 ordering rules, and wraps long groups over multiple lines.

## Dependencies

It depends on rustfmt import parsing, identifier sort keys, edition/style-edition configuration, and line-width wrapping.

## Integration Points

The file integrates with rustfmt's import-order regression suite and distinguishes language edition from formatting-style edition.

## Risks

Risks include accidentally switching to 2024 identifier ordering despite the style override, unstable sort order for mixed-case names, or bad wrapping after reorder.

## Test and Build Signals

Signals are fixture output diffs under `reorder_imports`; comparisons against the non-mixed-edition fixture show whether style edition is honored.

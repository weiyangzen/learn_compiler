# Research: sources/rustfmt/tests/source/width-heuristics.rs

## Purpose

This fixture tests rustfmt width heuristics for multiline pattern fields inside match arms when `max_width` is raised to 120.

## Important APIs and Data Structures

Important configuration sets `rustfmt-max_width: 120`. The code contains two `match` arms over `Enum::Var { ... }`, one that can fit at 120 but not at 100 and one that remains multiline.

## Control Flow

Rustfmt evaluates whether struct-pattern fields fit on one line under the active max width, rewrites the first case more compactly when allowed, and preserves multiline layout for the wider case.

## Dependencies

It depends on match-arm formatting, struct-pattern field formatting, and width computation.

## Integration Points

The file integrates with width-sensitive regression tests so changes in heuristics are intentional and visible.

## Risks

Risks include off-by-one width calculations, collapsing too many fields into a hard-to-read line, or failing to use the larger configured width.

## Test and Build Signals

Signals are fixture diffs when `max_width` is 120 versus default-width expectations.

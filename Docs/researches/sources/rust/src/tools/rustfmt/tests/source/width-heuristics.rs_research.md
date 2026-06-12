# Research: sources/rust/src/tools/rustfmt/tests/source/width-heuristics.rs

## Purpose

This rustfmt fixture verifies how width heuristics react to `rustfmt-max_width: 120` for struct-pattern fields in match arms. It distinguishes cases that fit on one line at width 120 from cases that should remain multi-line.

## Important APIs and Data Structures

The key data shapes are match arms using `Enum::Var { elem1, ... }` patterns and block bodies containing `return;`. The file-level rustfmt directive is the most important configuration API.

## Control Flow

Rustfmt parses the match expressions, computes available width for pattern fields, and decides whether to collapse or preserve multi-line field layout. Runtime control flow is irrelevant because the file is never meant to execute.

## Dependencies

The fixture depends only on rustfmt's parser and width-heuristic rules for match arms and braced patterns. `Enum` is intentionally undefined.

## Integration Points

It integrates with rustfmt regression tests for max-width-sensitive formatting. It protects behavior where a three-field pattern can fit under width 120 but a four-field pattern still exceeds the heuristic.

## Risks

The risk is that changing field names, comments, or the max-width directive can accidentally test a different threshold. Because the body is minimal, almost all meaning is in the exact source shape.

## Test and Build Signals

The build signal is rustfmt fixture comparison. A failed formatting test indicates the width heuristic or the expected output changed.

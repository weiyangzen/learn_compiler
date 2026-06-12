# Research: sources/rustfmt/tests/source/where-clause.rs

## Purpose

This fixture is the visual-indentation companion for where-clause formatting cases.

## Important APIs and Data Structures

Important configuration sets `rustfmt-indent_style: Visual`. The syntax repeats function signatures, trait methods, tuple structs, braced structs, trait bounds, impl methods, and higher-ranked closure predicates.

## Control Flow

Rustfmt applies visual indentation while deciding where to place `where`, how to align predicates, and how to wrap signatures that exceed max width.

## Dependencies

It depends on the same where-clause formatter as the RFC fixture, plus the visual indentation branch.

## Integration Points

The file integrates with tests that compare block and visual indentation behavior for identical generic/where-clause shapes.

## Risks

Risks include visual mode producing different semantic grouping, misaligned predicates after long function arguments, and regressions that only appear when indentation mode changes.

## Test and Build Signals

Signals are fixture output comparisons under `rustfmt-indent_style: Visual`.

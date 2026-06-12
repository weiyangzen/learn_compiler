# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/tests/top_entries.rs

## Purpose
Unit tests top-level parse entry points that require balanced trees and full input consumption.

## Important APIs/Data Structures
Exercises `TopEntryPoint::{SourceFile, MacroStmts, MacroItems, Pattern, Type, Expr, MetaItem}` through expect-test snapshots.

## Control Flow
Each test calls the shared `check` helper with source text and an inline expected tree/error rendering.

## Dependencies
Depends on `expect-test`, `TopEntryPoint`, and shared parser test rendering helpers.

## Integration Points
Verifies public parser entry modes used for files and macro expansion outputs.

## Risks
Entry-point recovery must wrap leftover input in error nodes while still producing a single valid root. Macro entry modes intentionally accept different top-level constructs than `SourceFile`.

## Test/Build Signals
Failures appear as inline snapshot diffs and catch full-consumption, root-kind, and error-message regressions.

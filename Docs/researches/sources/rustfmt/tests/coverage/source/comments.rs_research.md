# Research: sources/rustfmt/tests/coverage/source/comments.rs

## Purpose
This coverage fixture validates rustfmt's coverage mode against comment-heavy source. It is designed to show how formatting preserves, moves, or accounts for comments while reporting coverage information.

## Important APIs/Data Structures
- Symbols declared: main.
- Leading context: rustfmt-emit_mode: coverage; Here's a doc comment!; foo is bar; loooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooong comment!!!!!.
- File size: 7 line(s).

## Control Flow
The fixture is formatted by the coverage test harness, which runs rustfmt in coverage mode rather than normal source/target comparison only. The Rust code's own runtime behavior is not the focus.

## Dependencies
It depends on rustfmt's comment classifier, snippet recovery, and coverage transform paths. It has no meaningful external runtime dependencies.

## Integration Points
`src/test/mod.rs` discovers it under `tests/coverage/source` and feeds it to `check_files` in coverage mode.

## Risks
Comment placement is intentionally significant. Edits that simplify comments may reduce coverage for missing-snippet or comment-recovery behavior.

## Test/Build Signals
Passing coverage tests mean rustfmt can process the file without formatting failures. Regressions usually surface as coverage-mode diffs or comment preservation errors.

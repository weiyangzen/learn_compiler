# Research: sources/rust/src/tools/run-make-support/src/diff/mod.rs

## Purpose
This module provides snapshot-like text diff assertions with optional normalization and blessing support.

## Important APIs/Data Structures
`diff() -> Diff` constructs a `Diff` builder. `Diff` stores expected/actual text, names, optional expected file path, regex normalizers, optional `RUSTC_BLESS_TEST` directory, and a `DropBomb`.

## Control Flow
Callers set expected and actual content from files or text, add normalizers, then call `run` or `run_fail`. `run_common` applies normalizers to actual text and builds a unified diff with `similar::TextDiff`. `run` panics when differences remain unless blessing writes actual output to the source snapshot; `run_fail` expects a difference.

## Dependencies
It depends on `build_helper::drop_bomb::DropBomb`, `regex`, `similar`, std path APIs, and `crate::fs`.

## Integration Points
`lib.rs` re-exports `diff` and `Diff` for run-make tests that compare generated text or blessed snapshots.

## Risks
Blessing assumes `RUSTC_BLESS_TEST` points to the original test source directory. Normalizers apply only to actual text, so expected text must already contain replacement tokens. DropBomb requires a terminal `run`/`run_fail`.

## Test/Build Signals
`diff/tests.rs` checks matching text, panic formatting for mismatches, and normalization behavior.

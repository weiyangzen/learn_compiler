# Research: sources/rust/src/tools/tidy/src/known_bug.rs

## Purpose

`known_bug.rs` ensures crash/ICE regression tests under `tests/crashes` declare the known bug they cover through a `//@ known-bug: ` directive.

## Important APIs and Data Structures

The public API is `check(filepath, tidy_ctx)`. It uses `walk` with `filter_not_rust` and checks source lines for the required prefix. Path segment vectors identify auxiliary files.

## Control Flow

The check walks Rust files under the provided crash-test path. Files directly under `tests/crashes/auxiliary` are skipped because they support other tests and need not crash independently. Every other Rust file must contain a line starting with `//@ known-bug: ` or tidy emits an error.

## Dependencies

It depends on `crate::walk`, `crate::diagnostics::{CheckId, TidyCtx}`, and Rust path iteration. It assumes the `tests/crashes` directory shape.

## Integration Points

`main.rs` invokes this check with `tests_path.join("crashes")`. It enforces metadata consumed by test triage and expectations around crash regressions.

## Risks

The auxiliary exemption is path-pattern specific and only covers one nesting shape. The directive check is prefix-based, so spacing or alternate header syntax will not count.

## Test and Build Signals

`x test tidy` reports crash tests missing `//@ known-bug: `. Adding the directive or moving helper files under the recognized auxiliary directory clears the signal.

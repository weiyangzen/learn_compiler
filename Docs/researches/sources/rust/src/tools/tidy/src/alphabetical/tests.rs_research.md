# Research: sources/rust/src/tools/tidy/src/alphabetical/tests.rs

## Purpose

This test module verifies the alphabetical tidy check, including good sections, malformed markers, numeric sorting, multiline grouping, and bless-mode rewriting.

## Important APIs and Data Structures

Important helpers are `test`, `good`, `bad`, and `bless_test`. Tests create `TidyCtx`, start a check, call private `check_lines`, and compare stored errors or rewritten temp-file contents.

## Control Flow

Each test builds an inline source string with marker comments, invokes the checker, and asserts either no errors or a precise diagnostic. Bless tests write to a temporary path, enable `TidyFlags::new(true)`, run the checker, read back the rewritten file, and then re-check it as good.

## Dependencies

Dependencies are the parent `alphabetical` module, `diagnostics::{TidyCtx, TidyFlags}`, `tempfile`, and standard filesystem IO.

## Integration Points

It integrates with `cargo test -p tidy` and protects checker behavior without requiring a full repository walk. The tests also document intentional behaviors such as numeric tie-breaks and funny multiline number grouping.

## Risks

Risks include brittle exact diagnostic strings and line-number expectations. Some malformed-marker cases expect line `0`, so changing counting logic can break tests even if user-facing behavior seems improved.

## Test and Build Signals

Signals are passing unit tests for alphabetical ordering and bless mode. Failures usually point directly to marker parsing, sorting, or rewrite behavior.

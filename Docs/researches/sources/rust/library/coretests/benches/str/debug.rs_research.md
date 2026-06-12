# Research: sources/rust/library/coretests/benches/str/debug.rs

## Purpose

Benchmarks `Debug` formatting for `str` while asserting expected output and write-call counts for different escaping mixes.

## Important APIs and Data Structures

Important items are `CountingWriter`, its `fmt::Write` implementation, `assert_fmt`, and benchmarks `ascii_only`, `ascii_escapes`, `some_unicode`, `mostly_unicode`, and `mixed`.

## Control Flow

`assert_fmt` formats a string with `{:?}` into `CountingWriter`, checks the input length, output text, and number of `write_str` calls. Each benchmark runs that assertion once, then repeatedly calls `format!("{:?}", s)` through `black_box`.

## Dependencies

Depends on `std::fmt::{self, Write}` and `test::{Bencher, black_box}`.

## Integration Points

Included by `str.rs`. It integrates performance measurement with a small regression check for writer call minimization in `impl Debug for str`.

## Risks

Write-call counts are implementation details, so legitimate formatter changes can require updating expectations. All asserted strings are fixed 64-byte or known-size examples.

## Test and Build Signals

Build signal is successful formatting trait implementation. Runtime signal includes assertions before timing and benchmark output for each escape/unicode mix.

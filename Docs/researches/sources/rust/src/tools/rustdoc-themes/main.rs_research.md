# Research: sources/rust/src/tools/rustdoc-themes/main.rs

## Purpose

Extracts embedded theme CSS blocks from a rustdoc stylesheet and asks rustdoc to validate them with `--check-theme`.

## Important APIs and Data Structures

Important APIs are `get_themes` and `main`. `get_themes` scans lines between `/* Begin theme: ... */` and `/* End theme: ... */`, writes temporary CSS files under `build/tmp`, and returns their filenames.

## Control Flow

`main` validates that rustdoc and stylesheet paths were provided, extracts themes, errors if none were found, then runs the rustdoc binary with repeated `--check-theme <file>` arguments and exits nonzero on rustdoc failure.

## Dependencies

Depends only on the standard library and an external rustdoc executable. It writes temporary files whose names include a millisecond timestamp.

## Integration Points

Integrated with rustdoc CSS/theme validation in the Rust build/test pipeline. It converts a combined stylesheet into separate checkable theme files.

## Risks

Risks include marker-format drift, temporary file accumulation, timestamp collisions in very unusual concurrent runs, and trimming lines before writing, which may alter CSS whitespace-sensitive cases.

## Test and Build Signals

Signals are successful execution with at least one extracted theme and a zero status from rustdoc `--check-theme`.

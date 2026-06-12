# Research: sources/rust/library/std/src/sys/stdio/windows/tests.rs

## Purpose
Tests a boundary case in Windows console UTF-16 to UTF-8 conversion.

## Important APIs and Data Structures
Uses the private `utf16_to_utf8` helper from `windows.rs`.

## Control Flow
`zero_size_read` calls `utf16_to_utf8` with empty input and empty output buffers and asserts it returns zero.

## Dependencies
Depends on the Windows stdio module test configuration.

## Integration Points
Protects the early-return path used by `Stdin::read` when no UTF-16 data is available.

## Risks
This is a narrow regression test and does not cover surrogate or invalid-input behavior.

## Test and Build Signals
Passing indicates empty conversion does not call Windows APIs or fail on zero-sized buffers.

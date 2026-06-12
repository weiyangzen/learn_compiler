# Research: sources/rust/library/coretests/tests/bstr.rs

## Purpose

Tests debug and display formatting for `core::bstr::ByteStr`.

## Important APIs and Data Structures

Important API is `ByteStr::new` plus `format!("{:?}", ...)` and `format!("{}", ...)`.

## Control Flow

Tests construct byte strings containing printable and non-printable bytes and assert the formatted output uses expected byte-string escaping or lossy display behavior.

## Dependencies

Depends on `core::bstr::ByteStr` and formatting macros.

## Integration Points

Part of coretests for byte string formatting support.

## Risks

Formatting expectations are exact and can require updates if escaping policy changes.

## Test and Build Signals

Test signal is passing debug and display output assertions.

# Research: sources/rust/library/alloctests/tests/num.rs

## Purpose
Tests integer formatting into strings and numeric parsing/formatting helpers used by allocation-backed string conversions.

## Important APIs/Data Structures
Uses `core::fmt::NumBuffer`, `std::str::FromStr`, and macros `assert_nb!`, `uint_to_s!`, and `int_to_s!` to generate conversion assertions for signed and unsigned integer types.

## Control Flow
Macros expand cases that format numbers into buffers or strings, parse strings back with `FromStr`, and assert expected textual representations across integer widths and signs.

## Dependencies
Depends on core formatting internals and standard string parsing. Feature `int_format_into` is enabled at the test root.

## Integration Points
Covers numeric-to-string behavior that feeds `alloc::string` formatting and parsing APIs.

## Risks
Macro-generated coverage can hide missing edge values if the macro input list is incomplete. Internal `NumBuffer` APIs are unstable and can move or change.

## Test/Build Signals
Assertions on exact strings and parsed values are the main signal. Build failures indicate internal formatting API drift.

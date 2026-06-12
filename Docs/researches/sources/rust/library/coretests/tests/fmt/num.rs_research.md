# Research: sources/rust/library/coretests/tests/fmt/num.rs

## Purpose
This file validates numeric formatting behavior for integer types in the `coretests` suite. It covers zero, one, miscellaneous values, signed and unsigned limits, exponent-style formatting, flag combinations, sign-aware padding, debug hex formatting, and a runtime-width overflow panic case.

## Important APIs/Data Structures
The tests primarily exercise `format!` and the formatting traits behind decimal, binary, octal, lower/upper hex, lower/upper exponent, and debug hex output. `std::mem::size_of` is used to derive type-dependent limit strings for pointer-sized integers.

## Control Flow
The control flow is assertion-driven: each test builds formatted strings for representative integer values and compares them to exact expected text. The exponent precision test iterates over a signed integer range, with a reduced range under Miri. The width-too-long test is marked `should_panic`.

## Dependencies
The file depends on standard formatting machinery, integer min/max constants, test harness attributes, and conditional compilation for Miri.

## Integration Points
It is wired through the `fmt` module in the core library test crate and indirectly protects compiler and library changes affecting formatting internals, sign extension, integer-to-decimal conversion, and formatting option parsing.

## Risks
The highest-risk areas are exact text stability, platform width differences for `isize` and `usize`, precision/alternate flag combinations, and overflow behavior for runtime width calculations.

## Test/Build Signals
Passing this file signals that integer formatting remains byte-for-byte compatible across common specifiers and edge values. The Miri cfg is a signal that exhaustive loops can be too costly in interpreter-style runs.

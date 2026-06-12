# Research: sources/rust/library/alloctests/tests/fmt.rs

## Purpose
Tests allocation-backed formatting macros and writer behavior, including format string interface coverage, argument evaluation order, single evaluation, and interior-mutability interactions.

## Important APIs/Data Structures
Uses `std::fmt::{self, Write}`, `RefCell`, `ptr`, local formatter structs `A`, `B`, `C`, `D`, macro `t!`, macro `counter_fn!`, and formatting macros such as `format!`, `write!`, `print!`, and `format_args!`.

## Control Flow
The tests format literals and custom formatter types across width, precision, flags, positional arguments, named arguments, pointer formatting, and escaped braces. Later tests use counters and closures to confirm evaluation order and exactly-once evaluation.

## Dependencies
Imports formatting traits, `RefCell`, and pointer utilities. The file has `#![deny(warnings)]`, so warning-free formatting macro expansion is part of the build contract.

## Integration Points
Covers `alloc::fmt` and macro integration with heap-allocated `String` output. It is a high-level check over formatting machinery used throughout std and alloc.

## Risks
Formatting output is exact and can change with formatting spec updates. `deny(warnings)` makes benign warning changes fail the build. Evaluation-order tests are sensitive to macro expansion details.

## Test/Build Signals
Assertions compare formatted strings and counter values. Build success with warnings denied is also a strong signal.

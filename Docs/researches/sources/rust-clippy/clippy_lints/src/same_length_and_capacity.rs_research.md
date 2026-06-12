# Research: sources/rust-clippy/clippy_lints/src/same_length_and_capacity.rs

## Purpose
This file implements `SAME_LENGTH_AND_CAPACITY`, which warns when `Vec::from_raw_parts` or `String::from_raw_parts` receives the same expression for length and capacity.

## Important APIs/Data Structures
The pass is `SameLengthAndCapacity`. It uses `eq_expr_value` to compare the second and third call arguments semantically within the expression context.

## Control Flow
`check_expr` matches type-relative calls named `from_raw_parts` with at least three arguments. If the length and capacity expressions are equal, it determines whether the receiver type is `Vec` or `String` and emits a type-specific warning and help text.

## Dependencies
The lint uses HIR call/path structures, typeck node types, diagnostic item checks for `Vec`, lang item checks for `String`, expression equality helpers, and diagnostic help output.

## Integration Points
It is a standalone late expression lint. It focuses on unsafe reconstruction APIs where the same length/capacity expression is likely a memory-safety bug or semantic mistake.

## Risks
There can be rare valid cases where length equals capacity, but using the same expression is suspicious enough for a pedantic warning. The lint does not attempt a machine-applicable fix because the correct capacity source is context-specific.

## Test/Build Signals
Tests should cover `Vec::from_raw_parts`, `String::from_raw_parts`, equal versus distinct expressions, aliases, extra args, nonmatching functions, and macro spans. Build risks include diagnostic names and HIR type-relative call APIs.

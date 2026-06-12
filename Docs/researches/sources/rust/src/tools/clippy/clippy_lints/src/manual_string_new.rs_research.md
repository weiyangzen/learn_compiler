# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_string_new.rs

## Purpose
Detects manual construction of an empty `String` from `""` and suggests `String::new()`.

## Important APIs/Data Structures
`MANUAL_STRING_NEW` is implemented by `ManualStringNew`. Helpers include `is_expr_kind_empty_str`, `warn_then_suggest`, `parse_method_call`, and `parse_call`.

## Control Flow
`check_expr` skips macro expansions and first verifies the expression type is the language `String` struct. It then recognizes method calls on `""` such as `to_string`, `to_owned`, and `into`, plus function calls such as `String::from("")`, `String::try_from("")`, `From::from("")`, and `TryFrom::try_from("")`. Nested calls followed by unwrap-like methods are handled by recursively parsing the receiver call.

## Dependencies
Uses rustc type information, HIR calls and paths, string literal parsing, language item lookup for `String`, and Clippy diagnostics.

## Integration Points
This is a standalone late expression lint with no MSRV gate. It interacts with type checking to ensure the expression actually constructs a `String`, avoiding same-named methods returning other types.

## Risks
The path checks are syntactic for `String`, `From`, and `TryFrom`, so aliases may be missed. It intentionally standardizes style rather than fixing a behavioral bug.

## Test/Build Signals
Tests should include all recognized constructor forms, unwrap/expect after `try_from`, non-empty strings, non-String target types, aliases or imports that should not over-lint, and macro-expanded code.

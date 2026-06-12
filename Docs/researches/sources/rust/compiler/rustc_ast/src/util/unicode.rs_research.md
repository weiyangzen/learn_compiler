# Research: sources/rust/compiler/rustc_ast/src/util/unicode.rs

## Purpose
This file identifies Unicode text-flow control characters that can visually reorder source text. It provides a fast scanner used by diagnostics or lint-like checks that need to detect bidi control characters.

## Important APIs/Data Structures
- `TEXT_FLOW_CONTROL_CHARS` lists the relevant Unicode code points from U+202A through U+202E and U+2066 through U+2069.
- `contains_text_flow_control_chars` scans a UTF-8 string and returns whether any listed control character is present.

## Control Flow
The scanner searches for byte `0xE2`, which prefixes all listed UTF-8 encodings. When found, it checks the next two bytes for the `E2 80 AA..AE` and `E2 81 A6..A9` ranges, then advances past the three-byte sequence. If no prefix byte remains, it returns false.

## Dependencies
The function depends on `memchr` for fast byte search. It relies on the input being valid UTF-8, which is guaranteed by Rust `&str`.

## Integration Points
Lexer, diagnostics, or source validation paths can use the constant for reporting and the scanner for efficient detection before emitting warnings about confusing text-flow controls.

## Risks
The function is intentionally specialized to the listed UTF-8 ranges. Adding related Unicode controls requires updating both the constant and the byte matcher. The direct `idx..idx + 3` slice depends on valid UTF-8 and the fact that `0xE2` cannot appear as the final byte of a valid scalar's encoding in this context.

## Test/Build Signals
There are no direct tests here. Unicode-security diagnostics or lexer tests that include bidi controls are the expected integration signal.

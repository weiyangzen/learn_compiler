# Research: sources/sparse/char.c

## Purpose
This file parses C character and string literal contents, including escape sequences, wide strings, concatenation, and warnings for malformed or out-of-range escapes.

## Important APIs/data structures
Public functions are `get_char_constant` and `get_string_constant`; static `parse_escape` handles ordinary, hex, octal, named, and unknown escapes. It writes results into `struct expression` string fields and returns the token following a concatenated string sequence.

## Control flow
`get_char_constant` selects embedded or allocated token data, parses one escaped character, warns on empty or multi-character constants, and returns the value. `get_string_constant` scans adjacent string tokens, determines wide status, decodes escapes into a static buffer, allocates or reuses a `struct string`, and updates expression metadata.

## Dependencies
It depends on target character widths, sparse diagnostics, token/string allocation, expression structures, and `MAX_STRING`.

## Integration points
The parser uses these functions while converting lexer tokens into expression constants. The result feeds constant evaluation and type checking.

## Risks
The static buffer caps concatenated strings at `MAX_STRING` and is not reentrant. Escape range checks depend on bit widths. Wide and narrow string concatenation sets `is_wide` if any token is wide.

## Test/build signals
Sparse validation tests around literals, escape warnings, wide strings, and string concatenation are the behavioral signal.

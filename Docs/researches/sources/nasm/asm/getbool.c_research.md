# Research: sources/nasm/asm/getbool.c

## Purpose
`getbool.c` parses assembler-level boolean option values outside the preprocessor. It supports empty values, textual true/false spellings, and constant expressions.

## Important APIs/Data Structures
- `get_boolean_option(const char *str, bool *val)` parses a boolean value, updates `*val` on success, and returns a pointer into the original string after the consumed option.
- Recognized text pairs are `no/yes`, `false/true`, and `off/on`.
- It uses `struct tokenval`, `stdscan`, and evaluator `expr` vectors.

## Control Flow
The function trims leading spaces, duplicates the string for scanner mutation, and scans the first token. End of string, `]`, or `,` means true. A recognized identifier directly sets `*val`. Otherwise it calls `evaluate()` in critical mode, requires `is_really_simple()`, and sets the boolean according to `reloc_value() != 0`. On parse/evaluation errors it leaves the previous value unchanged. Before returning, it maps the scanner's consumed position in the duplicate buffer back to the original string.

## Dependencies
The file includes `compiler.h`, `nasm.h`, `asmutil.h`, `stdscan.h`, and `eval.h`. It also relies on expression helpers such as `is_really_simple()` and `reloc_value()`, NASM allocation helpers, and diagnostic functions.

## Integration Points
`directiv.c` uses this for `[DOLLARHEX]`. The behavior is intended to match preprocessor boolean option parsing closely enough for assembler directives.

## Risks
The scanner runs on a duplicated mutable buffer, while the returned pointer refers to the original string; pointer arithmetic must remain aligned with scanner token starts. Expression parsing is critical, so forward references are errors. Non-scalar expressions report an error and preserve the old value. Empty options default to true, which is convenient but can surprise callers expecting a required value.

## Test/Build Signals
Tests should cover empty input, trailing delimiters, all text spellings with case variations, numeric expressions, zero/nonzero constants, non-constant expressions, invalid expressions, null input, and returned-pointer behavior with leading spaces and comma-separated options.

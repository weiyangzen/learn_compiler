# Research: sources/rust/src/tools/clippy/clippy_lints/src/raw_strings.rs

## Purpose
Implements `NEEDLESS_RAW_STRINGS` and `NEEDLESS_RAW_STRING_HASHES`, identifying raw string literals that can be plain strings or can use fewer `#` delimiters.

## Important APIs/Data Structures
`RawStrings` stores `allow_one_hash_in_raw_strings`. `check_raw_string` computes whether raw syntax is needed and the minimum delimiter hash count. `hash_spans` returns source spans for removable hashes.

## Control Flow
As an `EarlyLintPass`, `check_expr` handles raw `format_args`, raw string literals, raw byte strings, and raw C strings. It skips external macros, verifies literal source prefixes, emits plain-string suggestions when possible, and separately emits hash-removal suggestions.

## Dependencies
Uses `clippy_config`, `clippy_utils` diagnostics and source snippets, rustc AST literal kinds, source-map span checks, and byte-position span arithmetic.

## Integration Points
Runs before HIR/type information and works directly on AST literal syntax. The `NEEDLESS_RAW_STRINGS` level controls whether the hash lint continues after a plain-string finding.

## Risks
Span arithmetic assumes ASCII prefixes and hashes. Source text checks are essential for macro hygiene and for avoiding edits to synthesized spans. Escapes, quotes, and trailing hashes drive correctness.

## Test/Build Signals
Tests should include raw strings, byte strings, C strings, format strings, zero/one/multiple hashes, embedded quotes and `"#` sequences, config allowing one hash, and macro/external macro cases.

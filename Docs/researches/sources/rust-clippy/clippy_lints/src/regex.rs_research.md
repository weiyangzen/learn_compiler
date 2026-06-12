# Research: sources/rust-clippy/clippy_lints/src/regex.rs

## Purpose
This file implements regex-related lints: `INVALID_REGEX`, `REGEX_CREATION_IN_LOOPS`, and `TRIVIAL_REGEX`. It validates literal or constant regex construction, flags repeated compilation in loops, and suggests simpler string APIs for trivial patterns.

## Important APIs/Data Structures
`RegexKind` distinguishes Unicode regexes, Unicode sets, bytes regexes, and bytes sets. `Regex` stores a `DefIdMap<RegexKind>` of known constructor functions and a loop stack of owner/span pairs. Helpers include `lint_syntax_error`, `const_str`, `is_trivial_regex`, `check_set`, and `check_regex`.

## Control Flow
`check_crate` resolves regex constructor paths into `definitions`. `check_expr` detects calls to those constructors, optionally warns if the call appears in the current loop and has a literal/constant pattern, then validates the pattern with `regex_syntax`. Loop expressions push onto `loop_stack`, and `check_expr_post` pops them. Regex sets iterate over array elements.

## Dependencies
The lint depends on `regex_syntax`, Clippy path lookup, constant evaluation, source span text, rustc def-id maps, HIR calls/literals/loops, and diagnostics.

## Integration Points
It recognizes constructors from `regex` and `regex::bytes` via `clippy_utils::paths`. It uses loop owner ids so only regex creation in the same body owner is considered inside the loop.

## Risks
Span mapping from regex parser offsets back to Rust source is delicate, especially escaped versus raw literals. Constant evaluation only catches compile-time strings, and trivial-regex advice can be context-dependent when compiled regex reuse is beneficial.

## Test/Build Signals
Tests should cover invalid escaped and raw regexes, const string patterns, regex sets, bytes regexes, loop and non-loop creation, trivial contains/starts/ends/equality cases, and span labels. Build risks include regex-syntax error API or path lookup changes.

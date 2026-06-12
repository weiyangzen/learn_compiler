# Research: sources/rust-clippy/clippy_lints/src/useless_concat.rs

## Purpose
Implements `USELESS_CONCAT`, warning when `concat!` has fewer than two meaningful arguments and can be replaced by the resulting literal.

## Important APIs/Data Structures
`UselessConcat` is a late lint pass. It uses macro backtraces, tokenization via `tokenize_with_text`, and source snippets to verify a local `concat!` invocation before suggesting the literal.

## Control Flow
`check_expr` only handles expanded string literals from the diagnostic `concat` macro. It recovers the original macro call, tokenizes it, rejects macro variables or multiple literal/argument forms, counts identifiers and commas, and suggests the final string literal when only the macro identifier and one literal-like argument are present.

## Dependencies
Depends on `clippy_utils` macro/source/token helpers, rustc AST literal kinds, lexer token kinds, HIR expressions, and diagnostic item `macro_concat`.

## Integration Points
Runs after macro expansion but uses backtrace/source checks to ensure the original invocation is local and directly editable.

## Risks
The token heuristic is deliberately narrow and can miss complex but equivalent invocations. Source recovery must avoid foreign/proc macro expansions and macro definitions containing `$`.

## Test/Build Signals
Tests should cover single string/bool literal args, multiple args, zero args if supported by macro behavior, foreign macros, proc macros, comments/spacing, and nested macro contexts. Build signal is macro-backtrace API compatibility.

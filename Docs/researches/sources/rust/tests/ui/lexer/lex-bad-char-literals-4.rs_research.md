# Research: sources/rust/tests/ui/lexer/lex-bad-char-literals-4.rs
## Purpose
This UI test targets lexer and early parser handling for tokens, literals, Unicode, line endings, comments, lifetimes, or invalid prefixes. The file comment notes: This test needs to the last one appearing in this file as it kills the parser

## Important APIs/Data Structures
Top-level declarations include static `c`.

Key declared items:
- `static c`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Most behavior occurs before semantic analysis: tokenization and early parsing must accept, reject, or recover from the exact source spelling.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc lexer, token tree construction, parser recovery, and diagnostic span rendering.

## Risks
- source encoding, Unicode normalization, and CR/LF handling are integral and easy to disturb with editor normalization.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

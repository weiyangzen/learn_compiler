# Research: sources/rust/tests/ui/lexer/lex-bad-char-literals-6.rs
## Purpose
This UI test targets lexer and early parser handling for tokens, literals, Unicode, line endings, comments, lifetimes, or invalid prefixes. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `main`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Most behavior occurs before semantic analysis: tokenization and early parsing must accept, reject, or recover from the exact source spelling. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc lexer, token tree construction, parser recovery, and diagnostic span rendering.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- source encoding, Unicode normalization, and CR/LF handling are integral and easy to disturb with editor normalization.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR: character literal may only contain one codepoint`; `~^ ERROR: character literal may only contain one codepoint`; `~^ ERROR: character literal may only contain one codepoint`; `~^ ERROR: mismatched types`. The file uses Rust UI annotation comments, so span placement is part of the build signal.

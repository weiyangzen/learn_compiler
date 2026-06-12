# Research: sources/rust/tests/ui/lexer/ident_normalization.rs
## Purpose
This UI test targets lexer and early parser handling for tokens, literals, Unicode, line endings, comments, lifetimes, or invalid prefixes. The file comment notes: Tests that identifiers are NFC-normalized as per https://rust-lang.github.io/rfcs/2457-non-ascii-idents.html Note that in the first argument of each function `K` is LATIN CAPITAL LETTER K

## Important APIs/Data Structures
Top-level declarations include fn `ident_nfc`, fn `raw_ident_nfc`, fn `lifetime_nfc`, fn `raw_lifetime_nfc`, fn `main`. Relevant crate/item attributes include `allow(non_snake_case)`.

Key declared items:
- `fn ident_nfc`
- `fn raw_ident_nfc`
- `fn lifetime_nfc`
- `fn raw_lifetime_nfc`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Most behavior occurs before semantic analysis: tokenization and early parsing must accept, reject, or recover from the exact source spelling.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc lexer, token tree construction, parser recovery, and diagnostic span rendering.

## Risks
- source encoding, Unicode normalization, and CR/LF handling are integral and easy to disturb with editor normalization.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.

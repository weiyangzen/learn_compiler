# Research: sources/rust/compiler/rustc_span/src/symbol/tests.rs

## Purpose
This file contains focused unit tests for the symbol interner and one lifetime-like identifier helper.

## Important APIs/Data Structures
- `Interner::prefill`, `intern_str`, and `intern_byte_str` are tested for shared string/byte-string indexing.
- `Symbol::new` and `ByteSymbol::new` are used to assert exact indices.
- `Ident::from_str`, `Ident::without_first_quote`, and `kw::Break` are used to verify quote stripping.
- `create_default_session_globals_then` supplies the session globals needed for regular `Symbol::intern` use.

## Control Flow
`interner_tests` creates an isolated empty interner, interns `"dog"` and `"cat"` through both UTF-8 and byte-string APIs, and verifies stable reuse of indices. `without_first_quote_test` runs inside default session globals, creates an identifier from `"'break"`, strips the first quote, and expects the keyword symbol `break`.

## Dependencies
The test imports the parent symbol module with `use super::*` and session-global setup from `crate::create_default_session_globals_then`.

## Integration Points
The interner test protects the contract that `Symbol` and `ByteSymbol` share storage and indices when their bytes match. The identifier test protects lifetime/raw-lifetime helper behavior used by parser and diagnostics code.

## Risks
- Exact index assertions are valid only because the test uses an isolated `Interner::prefill(&[], &[])`.
- The quote-stripping test requires session globals because `Ident::from_str` goes through the global symbol interner.

## Test/Build Signals
These are direct rustc_span unit tests. Failures point to symbol interner reuse, byte/string index sharing, or identifier quote handling regressions.

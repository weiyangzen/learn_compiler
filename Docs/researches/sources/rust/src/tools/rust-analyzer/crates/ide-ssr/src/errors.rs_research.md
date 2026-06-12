# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/errors.rs

## Purpose
This file centralizes SSR error construction and formatting. It gives parsing, resolving, and matching setup code a small common `SsrError` type plus `error!` and `bail!` macros.

## Important APIs/data structures
`SsrError(pub(crate) String)` is the crate's public error type and derives `Debug` and `PartialEq`. `SsrError::new` accepts any string-like message. The `Display` impl prefixes messages with `Parse error: `. The internal `error!` macro formats a message into `SsrError`; `bail!` returns early with such an error.

## Control flow
Callers use `bail!` for early validation failures and `error!` when constructing errors inside combinators such as `ok_or_else`. `lib.rs` implements `std::error::Error` for `SsrError`, completing the public error surface.

## Dependencies
The file depends only on standard formatting and the crate root's `SsrError` path in macros. It is used by `parsing.rs`, `resolving.rs`, and `lib.rs` setup code.

## Integration points
`SsrRule::from_str`, `SsrPattern::from_str`, `ResolvedRule::new`, and `MatchFinder` constructors expose `SsrError` to callers. Test utilities compare error strings through `Display`, so its formatting is observable.

## Risks
The display prefix says `Parse error` even for resolution or setup failures, which can be misleading for users. Since the inner string is crate-private, external callers cannot inspect structured error categories. Macro expansion paths are simple but must keep referring to the correct crate path if module layout changes.

## Test/build signals
Build signals come from every listed SSR module compiling with the shared `SsrError` and macros. Parser-facing behavior is indirectly exercised by the local parser test in `parsing.rs` and by the crate test module declared in `lib.rs`.

# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/label.rs

## Purpose
This file defines `Label`, a small wrapper type for user-facing IDE labels such as assist list entries. Its purpose is to encode label style expectations at construction time.

## Important APIs/data structures
`Label(String)` is the only data structure. `Label::new` validates that labels start with an uppercase character and do not end with a period. Implementations support comparison with `str` and `&str`, conversion into `String`, and `Display`/`Debug` formatting.

## Control flow
Construction calls `stdx::always!` with the formatting invariant and stores the string. Formatting and comparisons delegate directly to the inner string.

## Dependencies
The module depends only on `std::fmt` and `stdx::always`.

## Integration points
Assist, code action, and other IDE UI surfaces can use `Label` to avoid ad hoc label validation at call sites.

## Risks
The invariant is enforced by `always!`, not by a rich error type, so invalid labels are detected as an assertion-style signal rather than recoverable validation. The uppercase check is Unicode-aware through `char::is_uppercase`; callers expecting ASCII-only behavior should not assume it.

## Test/build signals
There are no tests in this file. Build-time type usage and downstream assist/code-action tests are the main signals.

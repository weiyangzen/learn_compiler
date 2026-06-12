# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/assert.rs

## Purpose
This file defines recoverable assertion macros. They log invariant violations while allowing release builds to continue unless debug assertions or the force feature are enabled.

## Important APIs and Data Structures
`always!` asserts a condition should be true and returns the condition value. `never!` asserts a condition should be false or marks unreachable code. Hidden exports expose `tracing::error` and `__FORCE`.

## Control Flow
In debug builds or with `force-always-assert`, failed `always!` panics through `assert!`; otherwise it logs and returns false. `never!` is implemented in terms of negated `always!`, with special arms for literal unreachable cases.

## Dependencies
It depends on `tracing::error` and crate feature `force-always-assert`.

## Integration Points
Other crates use these macros when a violated invariant is a bug but continuing is preferable to terminating in production. `span::map` uses `always!` to validate span ordering in `finish`.

## Risks
Release behavior can continue after a serious invariant violation, so callers must handle the returned bool. Formatting macro arms are deliberately constrained to literals.

## Test/Build Signals
Build verifies macro expansion across crates. Runtime signal comes from debug tests panicking on failures and release-style tests observing logged errors plus returned booleans.

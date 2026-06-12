# Research: sources/rust/library/core/src/unsafe_binder.rs

## Purpose

This file defines unstable macros for wrapping values into unsafe binders and unwrapping them back through compiler builtin syntax.

## Important APIs and Data Structures

- `unwrap_binder!` expands to `builtin # unwrap_binder`.
- `wrap_binder!` expands to `builtin # wrap_binder`.
- Both macros accept either an expression alone or an expression plus explicit type after a semicolon.

## Control Flow

There is no ordinary runtime control flow. Macro expansion forwards the given tokens to compiler-supported builtin syntax. Type-directed forms pass both expression and type to the builtin.

## Dependencies

The macros use `#[allow_internal_unstable(builtin_syntax)]` because they expose compiler builtin syntax through library macros. They are gated by the unstable `unsafe_binders` feature.

## Integration Points

These macros are part of the experimental unsafe binders feature and serve as the library-facing spelling for compiler operations. Their behavior is defined jointly by this file and compiler support for `builtin # wrap_binder` and `builtin # unwrap_binder`.

## Risks

The feature is unstable and issue-tracked, so syntax and semantics may change. Because the actual operation is a compiler builtin, local edits here can easily desynchronize diagnostics, parsing, or type expectations from compiler implementation. Misuse may undermine the safety model of unsafe binders once the feature is used by other code.

## Test and Build Signals

Useful signals are compiler UI tests for macro syntax, feature-gate diagnostics, typed and untyped forms, and round-trip behavior. Building `core` verifies macro definitions parse but does not validate the deeper binder semantics.

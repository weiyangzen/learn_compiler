# Research: sources/rust/library/core/src/result.rs

## Purpose
This file defines `core::result::Result<T, E>`, the central success-or-failure enum used for recoverable errors in `core`. It provides the public `Ok(T)`/`Err(E)` representation, combinator API, panic and unchecked extraction helpers, zero-or-one iterators, collection short-circuiting, and `Try`/residual integration that lets `?` work with `Result`.

## Important APIs/data structures
- `pub enum Result<T, E> { Ok(T), Err(E) }` is marked `#[must_use]`, has `Ok` and `Err` lang items, and derives/implements comparison, hashing, debug, clone, and ordering behavior.
- Query and conversion methods include `is_ok`, `is_ok_and`, `is_err`, `is_err_and`, `ok`, `err`, `as_ref`, `as_mut`, `as_deref`, and `as_deref_mut`.
- Transforming methods include `map`, `map_or`, `map_or_else`, unstable `map_or_default`, `map_err`, `inspect`, `inspect_err`, `and`, `and_then`, `or`, and `or_else`.
- Extraction APIs include `expect`, `unwrap`, `unwrap_or_default`, `expect_err`, `unwrap_err`, unstable `into_ok`, unstable `into_err`, `unwrap_or`, `unwrap_or_else`, `unwrap_unchecked`, and `unwrap_err_unchecked`.
- Reference-specific helpers on `Result<&T, E>` and `Result<&mut T, E>` provide `copied` and `cloned`.
- Nested-structure helpers include `Result<Option<T>, E>::transpose` and `Result<Result<T, E>, E>::flatten`.
- Iterator types `Iter<'a, T>`, `IterMut<'a, T>`, and `IntoIter<T>` wrap an `Option` and implement `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, and `TrustedLen`.
- Trait integrations include `IntoIterator` for owned/shared/mutable `Result`, `FromIterator<Result<A, E>> for Result<V, E>`, `ops::Try`, `FromResidual`, and `Residual`.

## Control flow
Most methods are direct `match self` dispatch over `Ok` and `Err`. Success-path combinators apply closures only to `Ok` payloads and pass errors through unchanged; error-path combinators mirror that for `Err`. Eager methods such as `map_or`, `and`, `or`, and `unwrap_or` consume already-built fallback values, while lazy methods such as `map_or_else`, `and_then`, `or_else`, and `unwrap_or_else` call closures only on the matching branch.

Panic extraction routes through `unwrap_failed` when a debug-formatted opposite variant must be reported. The implementation has separate code for `panic = "immediate-abort"` to avoid constructing a `dyn Debug` object that would be discarded. Unchecked extraction uses `hint::unreachable_unchecked()` after matching the impossible branch; `unwrap_unchecked` explicitly forgets the error value to avoid an extra const drop bound.

Iterator construction converts `Ok` into `Some` and `Err` into `None`; `next` and `next_back` both `take()` the single stored item. `FromIterator` delegates to `iter::try_process`, preserving `collect::<Result<_, _>>()` behavior that stops at the first error. `Try::branch` maps `Ok(v)` to `ControlFlow::Continue(v)` and `Err(e)` to `ControlFlow::Break(Err(e))`, while `FromResidual` converts residual errors through `From`.

## Dependencies
- Uses `crate::iter::{self, FusedIterator, TrustedLen}` for the lightweight iterators and `FromIterator` short-circuit collection.
- Uses `crate::ops::{self, ControlFlow, Deref, DerefMut}` for `Try`, residual conversions, and deref adapters.
- Uses `crate::marker::Destruct` and many `#[rustc_const_*]` gates to support const variants of common methods.
- Uses `crate::{convert, fmt, hint}` for `Infallible`, panic formatting, and unchecked unreachable control flow.
- Relies on `Option` internally for result iterators and on core traits such as `Default`, `Clone`, `From`, and comparison traits through bounds.

## Integration points
- `#[lang = "Ok"]`, `#[lang = "Err"]`, and `#[rustc_diagnostic_item = "Result"]` tie this file to compiler diagnostics and language lowering.
- The `Try`, `FromResidual`, and `Residual` impls are the standard-library side of `?` and `Yeet` residual propagation for `Result`.
- `FromIterator` makes iterator pipelines collect fallible items into a single `Result`, an idiom used throughout parsing, allocation, and conversion code.
- `IntoIterator` for `Result` lets it participate in iterator chains as a zero-or-one collection of success values.
- `transpose`, `flatten`, and `as_deref*` connect `Result` with nested `Option`/`Result` workflows and smart-pointer/string-like success values.

## Risks
- Any behavior change to `Try` or residual conversion affects language-level `?` semantics, so even small changes have broad compatibility impact.
- `unwrap_unchecked` and `unwrap_err_unchecked` are explicitly unsafe; their branch assumptions must remain exact or callers can hit undefined behavior.
- Panic messages and `#[track_caller]` placement are observable in tests and diagnostics.
- Const variants carry additional `Destruct`, `FnOnce`, and feature-gate constraints; rewriting methods through non-const helpers can accidentally regress const usability.
- `FromIterator` short-circuits and therefore intentionally skips later iterator side effects after the first `Err`.

## Test/build signals
- The file is densely annotated with `#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, and `#[rustc_const_unstable]`, indicating many API-stability and const-eval compiletest expectations.
- Rustdoc examples cover most public APIs and are expected to compile as documentation tests.
- High-value validation areas are `?` desugaring, `collect::<Result<_, _>>()` short-circuiting, panic diagnostics, unchecked extraction UB preconditions, and iterator size/fusion contracts.
- No local test module appears in the file; coverage is expected through the standard library tests, compiler tests for `Try`, and rustdoc examples.

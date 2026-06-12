# Research: sources/rust/library/core/src/option.rs

## Purpose

This file defines the `core::option::Option<T>` enum, its stable and unstable inherent methods, iterator adapters, conversion traits, comparison traits, `Try` integration, and array/reference flattening helpers. It is one of the central control-flow abstractions in `core`: `Some(T)` represents presence, `None` represents absence, and many APIs are designed to make the zero-or-one value case compose with iterators, `Result`, pinning, and the `?` operator.

The file also contains extensive public documentation examples. Those examples are an important part of the file's behavior surface because `Option` is stable from Rust 1.0 and many methods are exposed as const-stable or const-unstable APIs.

## Important APIs/Data Structures

- `pub enum Option<T> { None, Some(T) }` is marked with `#[lang = "Option"]`, `#[lang = "None"]`, `#[lang = "Some"]`, and `#[rustc_diagnostic_item = "Option"]`, making it a compiler-known type.
- Query methods include `is_some`, `is_some_and`, `is_none`, and `is_none_or`.
- Reference and pin adapters include `as_ref`, `as_mut`, `as_pin_ref`, `as_pin_mut`, `as_slice`, `as_mut_slice`, `as_deref`, and `as_deref_mut`.
- Value extraction methods include `expect`, `unwrap`, `unwrap_or`, `unwrap_or_else`, `unwrap_or_default`, and unsafe `unwrap_unchecked`.
- Transforming and boolean-composition methods include `map`, `inspect`, `map_or`, `map_or_else`, `map_or_default`, `ok_or`, `ok_or_else`, `and`, `and_then`, `filter`, `or`, `or_else`, `xor`, `zip`, `zip_with`, and unstable `reduce`.
- Entry-like mutation methods include `insert`, `get_or_insert`, `get_or_insert_default`, `get_or_insert_with`, and unstable `get_or_try_insert_with`.
- State-moving methods include `take`, `take_if`, and `replace`.
- Specialized impl blocks provide `transpose` for `Option<Result<T, E>>`, `unzip` for `Option<(T, U)>`, `flatten` for `Option<Option<T>>`, unstable `flatten_ref` and `flatten_mut` for reference forms, and unstable `[Option<T>; N]::transpose`.
- Iterator support is built around a private `Item<A> { opt: Option<A> }` wrapper plus public `Iter<'a, A>`, `IterMut<'a, A>`, `IntoIter<A>`, and unstable `OptionFlatten<A>`.
- Trait implementations cover `Clone`, `Default`, `IntoIterator`, `From<T>`, `From<&Option<T>>`, `From<&mut Option<T>>`, `PartialEq`, `PartialOrd`, `Ord`, `FromIterator<Option<A>>`, `Try`, `FromResidual`, and `Residual`.

## Control Flow

Most methods are direct two-arm matches on `self`: the `Some` arm applies a closure, returns or mutates the payload, or forwards into a nested abstraction; the `None` arm returns a default, residual, or panic path. The file deliberately keeps many methods small and inline so callers can optimize away the branch when the discriminant is known.

Panic control flow is isolated in `unwrap_failed` and `expect_failed`, both cold, track-caller functions. `expect_failed` routes through `panic_display(&msg)` while `unwrap_failed` uses a fixed static message. `unwrap_unchecked` is the unchecked variant and turns `None` into `hint::unreachable_unchecked`, making the caller's safety precondition central.

Mutation methods use `mem::replace`, `mem::forget`, and `as_mut().unwrap_unchecked()` to express "after this point the option is definitely `Some`" without requiring unnecessary const `Destruct` bounds. `get_or_try_insert_with` integrates with `Try`: if the closure returns a residual, insertion is skipped and the residual is propagated; otherwise the inserted or existing value is returned as a mutable reference in the residual's `TryType`.

Iterator control flow uses `Item::next` and `Item::next_back` to call `self.opt.take()`. This makes every option iterator yield at most once, gives exact size hints through the private `len` helper, and supports `FusedIterator`, `ExactSizeIterator`, and `TrustedLen`.

The `Try` impl maps `Some(v)` to `ControlFlow::Continue(v)` and `None` to `ControlFlow::Break(None)`. `FromResidual<Option<Infallible>>` and `FromResidual<Yeet<()>>` both reconstruct `None`, which is the basis for `?` on `Option`.

## Dependencies

The file depends on `crate::iter` traits and helpers, `crate::ops::{ControlFlow, Deref, DerefMut, Residual, Try}`, `crate::panicking::{panic, panic_display}`, `crate::pin::Pin`, `crate::{cmp, convert, hint, mem, slice}`, `crate::marker::Destruct`, and `crate::clone::TrivialClone`.

Unsafe code depends on layout assumptions for `as_slice` and `as_mut_slice`, using `mem::offset_of!(Self, Some.0)`, raw pointer arithmetic, and `slice::from_raw_parts` or `from_raw_parts_mut`. Pin adapters depend on `Pin::new_unchecked` and `Pin::get_unchecked_mut` with comments explaining why the inner value remains pinned.

Const support depends on many `rustc_const_stable`, `rustc_const_unstable`, and internal `const_hack` workarounds. Several APIs have feature gates such as `option_get_or_try_insert_with`, `option_zip`, `option_reduce`, `option_into_flat_iter`, `option_reference_flattening`, and `option_array_transpose`.

## Integration Points

`Option<T>` is a lang item consumed by the compiler, diagnostics, pattern lowering, MIR/codegen, const evaluation, and the `?` operator. The `Try`/residual impls integrate it with generic try control flow. `FromIterator<Option<A>>` integrates it with iterator collection by short-circuiting on the first `None` through `iter::try_process`.

The iterator types integrate with the broader iterator trait hierarchy and promise `TrustedLen` when the zero-or-one invariant holds. The `From<&Option<T>>` and `From<&mut Option<T>>` impls connect method adapters with conversion traits. The pin adapters expose `Option` as a transparent holder for pinned optional fields, which is important for async/future state machines and manually pinned structs.

Panic integration is through `crate::panicking`, and `#[track_caller]` preserves source locations for `unwrap`, `expect`, unchecked precondition failures in debug tooling, and closure-based fallbacks that panic.

## Risks

The most sensitive risks are unsafe layout and aliasing assumptions in `as_slice`, `as_mut_slice`, pin projection, and `unwrap_unchecked`. Any enum layout change, offset calculation change, or raw pointer validity rule change can invalidate those implementations.

Const stabilization attributes are a maintenance risk: a method may be runtime-correct but not valid under the const trait, drop, or closure rules encoded by its bounds. The file has several explicit `FIXME(const-hack)` comments, so future const-eval changes can require careful simplification.

Trait impls for comparison, iteration, and `Try` are fundamental compatibility points. Behavioral changes in `None < Some(_)`, short-circuit collection, size hints, or residual conversion would affect a huge amount of downstream code and compiler behavior.

Unstable APIs such as `reduce`, `into_flat_iter`, reference flattening, array transpose, and `get_or_try_insert_with` are likely to evolve; reports or tools treating them as stable should inspect feature gates.

## Test/Build Signals

The file itself contains many doc examples, including `should_panic`, `no_run`, and feature-gated snippets. Those examples exercise API contracts and are part of Rust's documentation-test signal when the library test suite is run.

Build-sensitive signals include lang item attributes, stability attributes, const-stability attributes, `#[track_caller]`, `#[inline]` and `#[cold]` placement, and `TrustedLen` unsafe impls. A compile failure in `core` around this file is often caused by trait-system, const-eval, lang-item, or iterator contract changes rather than ordinary syntax alone.

Runtime behavior is mostly covered indirectly by core/std tests that exercise option methods, iterator adapters, panic messages, and `?` desugaring. Unsafe portions should be considered candidates for Miri or compiler test coverage when modified.

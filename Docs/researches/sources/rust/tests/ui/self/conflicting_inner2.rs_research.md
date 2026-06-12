# Research: sources/rust/tests/ui/self/conflicting_inner2.rs

## Purpose
`conflicting_inner2.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `TryChunks`, impl `TryChunks`, fn `take`, trait `Stream`, fn `poll_next`, trait `StreamExt`. It is driven by //@ run-pass, //@ revisions: default feature, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 9: `struct` `TryChunks` declared as `struct TryChunks;`
- line 11: `impl` `TryChunks` declared as `impl TryChunks {`
- line 13: `fn` `take` declared as `fn take(self: std::pin::Pin<&mut Self>) -> usize {`
- line 19: `trait` `Stream` declared as `trait Stream {`
- line 20: `fn` `poll_next` declared as `fn poll_next(self: std::pin::Pin<&mut Self>);`
- line 24: `trait` `StreamExt` declared as `trait StreamExt: Stream {`
- line 26: `fn` `take` declared as `fn take(self) -> usize where Self: Sized`
- line 32: `impl` `StreamExt for T where T: Stream` declared as `impl<T: ?Sized> StreamExt for T where T: Stream {}`
- line 34: `impl` `Stream for TryChunks` declared as `impl Stream for TryChunks {`
- line 35: `fn` `poll_next` declared as `fn poll_next(self: std::pin::Pin<&mut Self>) {`
- line 41: `impl` `Stream for &mut S` declared as `impl<S: ?Sized + Stream + Unpin> Stream for &mut S {`
- line 43: `fn` `poll_next` declared as `fn poll_next(mut self: Pin<&mut Self>) {`
- line 49: `impl` `Stream for Pin<P>` declared as `impl<P> Stream for Pin<P>`
- line 55: `fn` `poll_next` declared as `fn poll_next(self: Pin<&mut Self>) {`
- line 60: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `//@ revisions: default feature`
- line 3: `#![cfg_attr(feature, feature(arbitrary_self_types))]`
- line 12: `#[allow(dead_code)]`
- line 18: `#[allow(dead_code)]`
- line 23: `#[allow(dead_code)]`
- line 25: `#[allow(dead_code)]`
- line 40: `#[allow(dead_code)]`
- line 42: `#[allow(dead_code)]`
- line 48: `#[allow(dead_code)]`
- line 54: `#[allow(dead_code)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 36: `assert_eq!(self.take(), 1);`
- line 56: `self.get_mut().as_mut().poll_next()`
- line 62: `item.as_mut().poll_next();`

## Dependencies
- line 5: `use std::pin::Pin`
- line 6: `use std::ops::DerefMut`
- line 7: `use std::marker::Unpin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/conflicting_inner2.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- Revision-specific directives mean one source file can produce multiple compiletest configurations.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `Self`, `Sized`, `Deref`.

## Test and Build Signals
- Source size: 63 line(s); detected named item count: 15.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass; //@ revisions: default feature
- Attributes/features: #![cfg_attr(feature, feature(arbitrary_self_types))]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]; #[allow(dead_code)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.

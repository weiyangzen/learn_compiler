# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/crosspointer_transmute.rs

## Purpose
Implements the helper check for `CROSSPOINTER_TRANSMUTE`, detecting transmutes between `T` and `*T` in either direction.

## Important APIs/Data Structures
The exported `check` function receives the lint context, expression span, source type, and destination type. It pattern matches `ty::RawPtr` and compares pointee type equality.

## Control Flow
If `from_ty` is a raw pointer whose pointee equals `to_ty`, it lints transmute from pointer to pointee. If `to_ty` is a raw pointer whose pointee equals `from_ty`, it lints transmute from value to pointer. Otherwise it returns `false`.

## Dependencies
Depends on the parent module's lint declaration, Clippy `span_lint`, rustc middle types, and HIR expression spans.

## Integration Points
Called from `transmute/mod.rs` after `useless_transmute` and before many other transmute checks. Its boolean return participates in the dispatcher's `linted` short-circuit state.

## Risks
Only exact type equality is considered. New pointer metadata or type-normalization behavior could affect matches.

## Test/Build Signals
Tests should cover `*const T -> T`, `T -> *const T`, mutability variants, nonmatching pointee types, references, and cases already handled by useless transmute.

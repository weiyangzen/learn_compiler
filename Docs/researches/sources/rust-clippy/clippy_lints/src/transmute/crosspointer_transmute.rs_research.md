# Research: sources/rust-clippy/clippy_lints/src/transmute/crosspointer_transmute.rs

## Purpose
Implements the helper for the `CROSSPOINTER_TRANSMUTE` lint. It detects transmutes between `T` and `*T` in either direction, which often indicate accidentally confusing a value with a pointer to that value.

## Important APIs/Data Structures
The file exposes `pub(super) fn check(cx, e, from_ty, to_ty) -> bool`. It pattern matches `rustc_middle::ty::TyKind` for raw pointer types and compares pointee types with the opposite transmute endpoint.

## Control Flow
`check` matches `(RawPtr(pointee), to_ty)` and `(from_ty, RawPtr(pointee))`. If the pointee equals the other side, it emits `CROSSPOINTER_TRANSMUTE` on the transmute expression and returns `true`; otherwise it returns `false`.

## Dependencies
It depends on the parent module's lint declaration, rustc type kinds, `LateContext`, HIR expression spans, and `span_lint`.

## Integration Points
This helper is invoked from `transmute/mod.rs` after `useless_transmute` and before later transmute checks. Its boolean return contributes to the parent lint dispatch short-circuiting.

## Risks
It only handles raw pointer types and direct pointee equality. It does not suggest a fix because the intended operation is ambiguous and may be fundamentally wrong.

## Test/Build Signals
No inline tests are present. UI tests should cover `T -> *T`, `*T -> T`, unrelated pointer transmutes, and interactions with other transmute lints.

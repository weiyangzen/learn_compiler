# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/inline.rs

## Purpose
Parses standard `#[inline]` forms and internal `#[rustc_force_inline]` into `InlineAttr` variants.

## Important APIs/data structures
`InlineParser` maps no args, `always`, and `never` to `InlineAttr::{Hint, Always, Never}`. `RustcForceInlineParser` maps optional string reasons to `InlineAttr::Force`.

## Control flow
`InlineParser::convert` handles `NoArgs`, one-item list, and warns on name-value input via `ILL_FORMED_ATTRIBUTE_INPUT`. `RustcForceInlineParser` accepts no args, list with one string literal, or name-value string and wraps the optional reason in the force-inline variant.

## Dependencies
Uses `rustc_hir::attrs::{AttributeKind, InlineAttr}`, shared parser prelude, and duplicate warning/future-error handling.

## Integration points
Codegen and MIR optimization paths consume `AttributeKind::Inline`. Target checking allows functions, methods, closures, delegations, and warns on several legacy/misplaced targets.

## Risks
A FIXME notes that `inline` and `rustc_force_inline` are separate parsers, so mutual exclusion is not enforced here.

## Test/build signals
Cover `#[inline]`, `#[inline(always)]`, `#[inline(never)]`, invalid name-value input, force-inline reason forms, duplicate inline warnings, and target diagnostics.

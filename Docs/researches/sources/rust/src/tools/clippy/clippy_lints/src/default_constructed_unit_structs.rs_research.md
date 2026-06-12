# Research: sources/rust/src/tools/clippy/clippy_lints/src/default_constructed_unit_structs.rs

## Purpose
This module implements `DEFAULT_CONSTRUCTED_UNIT_STRUCTS`, a complexity lint that flags `T::default()` or `<T>::default()` when `T` is a unit struct whose value can be constructed by naming the type directly.

## Important APIs/Data Structures
The pass is `DefaultConstructedUnitStructs`, declared with `declare_lint_pass!`. Helper `is_alias` rejects type aliases because associated type-like paths cannot always be used as constructors.

## Control Flow
`check_expr` matches a zero-argument call whose callee is a type-relative path resolving to the `default_fn` diagnostic item. It confirms the expression type is a struct with a const/unit constructor, rejects non-exhaustive field lists, macro expansions, aliases, and unsuggestable inferred types, then emits a multipart removal suggestion that deletes `.default()` and, for angle-bracket syntax, the leading `<`.

## Dependencies
It depends on rustc HIR path resolution, ADT metadata, constructor kind information, `clippy_utils::is_ty_alias`, source text checks, and rustc diagnostic item `sym::default_fn`.

## Integration Points
The lint participates as a standard late lint pass and uses Clippy's diagnostic helper to emit machine-applicable multipart suggestions. Its registry entry is in `declared_lints.rs`.

## Risks
The lint must avoid aliases and inferred placeholder paths because replacing a method call with a bare path can become invalid syntax or change name resolution. Span surgery is delicate for `<T>::default()` and macro-generated paths.

## Test/Build Signals
Tests should cover unit structs, tuple/field structs that must not lint, aliases, non-exhaustive unit-like structs, macro expansions, and both `T::default()` and `<T>::default()` source forms.

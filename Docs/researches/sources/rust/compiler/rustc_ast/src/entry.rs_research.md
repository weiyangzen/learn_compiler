# Research: sources/rust/compiler/rustc_ast/src/entry.rs

## Purpose

`entry.rs` classifies whether a function-like item is the crate entry point, a test harness entry point, a non-entry nested `main`, or unrelated.

## Important APIs and Data Structures

- `EntryPointType` variants: `None`, `MainNamed`, `RustcMainAttr`, and `OtherMain`.
- `entry_point_type(has_rustc_main, at_root, name)` performs the classification from an attribute flag, root-position flag, and optional symbol name.

## Control Flow

The function gives `#[rustc_main]` priority over the name-based rule. Without that attribute, it checks whether the symbol is `main`; root-level `main` becomes `MainNamed`, while nested `main` becomes `OtherMain` for diagnostics. Non-`main` or unnamed inputs become `None`.

## Dependencies

The module depends only on `rustc_span::Symbol` and the interned `sym::main` symbol.

## Integration Points

Parser/resolver or entry-point discovery code can call this after inspecting item attributes and module nesting. The `OtherMain` classification is useful for diagnostics that distinguish a real missing entry point from a nested function named `main`.

## Risks

This is purely syntactic and attribute-based. Callers must ensure `has_rustc_main`, `at_root`, and `name` are computed in the correct context. Future entry-point attributes or crate types would need explicit extension here.

## Test and Build Signals

UI tests for binary entry points, test harness `#[rustc_main]`, nested `main`, and missing-main diagnostics are the strongest signals. Build coverage is minimal because the API is small and has no derives beyond `Debug`.

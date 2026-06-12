# Research: sources/rust-clippy/clippy_lints_internal/src/symbols.rs

## Purpose

This internal lint module discourages string-based symbol handling in Clippy. It warns on `Symbol::intern("literal")` and on comparisons using `symbol.as_str()` when a preinterned `sym::...` or `kw::...` constant can be used.

## Important APIs/Data Structures

It declares `INTERNING_LITERALS` and `SYMBOL_AS_STR`. `Symbols` stores `symbol_map: FxHashMap<u32, (&'static str, Symbol)>`, mapping interned symbol values to the module prefix and constant name. Helpers produce literal, expression, and pattern suggestions.

## Control Flow

`check_crate` populates `symbol_map` from rustc `kw`, rustc `sym`, and Clippy `sym` modules, skipping local module definitions. `check_expr` first detects calls to the `SymbolIntern` diagnostic item with string literal arguments. It then detects `Symbol::as_str` calls and inspects the parent binary comparison or match expression for string literal patterns to replace, removing the `.as_str()` span in a multipart suggestion.

## Dependencies

The module uses local `internal_paths` for symbol module and method lookups, Clippy diagnostics, rustc HIR nodes, MIR constant evaluation of symbol constants, `FxHashMap`, and `Applicability`.

## Integration Points

`lib.rs` registers `Symbols` as a late pass. The lint integrates with `clippy_utils/src/sym.rs` conventions by suggesting existing constants and asking developers to add missing symbols there when needed.

## Risks

When linting `clippy_utils` itself, local module children are skipped, so suggestions may be less precise. Generated fallback names replace non-alphanumeric characters with underscores and can be incorrect. The `as_str` lint only handles parent binary and match contexts.

## Test/Build Signals

UI tests should cover known symbol constants, unknown literal fallback names, binary comparisons, match arms, and local-module behavior. Compilation validates symbol constant evaluation and diagnostic item lookup.

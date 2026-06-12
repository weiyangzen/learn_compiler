# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/symbols.rs

## Purpose
This internal lint encourages Clippy code to use preinterned symbol constants instead of string interning or comparing `Symbol::as_str()` output to string literals.

## Important APIs/Data Structures
The pass is `Symbols`, with a `symbol_map: FxHashMap<u32, (&'static str, Symbol)>` mapping interned symbol values to suggested module prefixes and names. It declares `INTERNING_LITERALS` and `SYMBOL_AS_STR`.

## Control Flow
`check_crate` populates the symbol map by scanning rustc `kw`, rustc `sym`, and Clippy `sym` modules for `Symbol` constants and evaluating their const values. `check_expr` detects calls to the `SymbolIntern` diagnostic item with string literal arguments, and detects `Symbol::as_str()` when its parent comparison or match can provide literal patterns. It then removes the `as_str()` call and replaces literals/patterns with symbols.

## Dependencies
The pass uses `internal_paths` for modules and `SYMBOL_AS_STR`, rustc const evaluation, HIR parent lookup, pattern walking, and Clippy diagnostic helpers.

## Integration Points
Registered as a late pass in `lib.rs`. Suggestions point developers toward adding missing symbols to `clippy_utils/src/sym.rs`.

## Risks
When linting `clippy_utils` itself, local module children are skipped, so suggestions for some symbols may be less precise. Literal-to-symbol conversion is marked `MaybeIncorrect` because synthesized symbol names may not exist.

## Test/Build Signals
Tests should cover `Symbol::intern("...")`, binary comparisons using `as_str()`, match arms with string literal patterns, and unknown literals that require a new symbol.

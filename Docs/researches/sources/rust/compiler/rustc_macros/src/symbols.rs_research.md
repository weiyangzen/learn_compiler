# Research: sources/rust/compiler/rustc_macros/src/symbols.rs

## Purpose

This proc macro builds rustc's predefined symbol and keyword tables from a `symbols!` invocation. It emits constants for keyword and symbol names plus an `Interner::with_extra_symbols` constructor prefilled with all predefined strings.

## Important APIs/data structures

`Input` contains `Keywords { ... }` and `Symbols { ... }`. `Keyword` maps an identifier to a string literal. `Symbol` maps an identifier to `Value`, which can be the identifier name, a string literal, an `env!` value, or an unsupported expression.

`Entries` tracks string-to-index assignments and duplicate locations. `symbols` appends compile errors to the generated output; `symbols_with_errors` performs parse, validation, and code generation.

## Control flow

The macro parses keyword and symbol lists, inserts keywords first, then literal/name symbols, then ASCII digits and letters. Environment-backed symbols are processed last through `proc_macro::tracked::env_var` and may reuse an existing index. The output defines base offsets for digits and upper/lowercase letters, `PREDEFINED_SYMBOLS_COUNT`, generated `kw_generated` and `sym_generated` modules, and interner prefill logic.

## Dependencies

The implementation uses `syn`, `quote`, `proc_macro2`, `std::collections::HashMap`, and `proc_macro::tracked` for environment tracking. Generated code assumes `Symbol` and `Interner` are in scope in the target module.

## Integration points

The macro is used by `rustc_span/src/symbol.rs` to define `kw` and `sym` constants. The generated indices are part of the compiler's interned-symbol layout, including optimized base ranges for one-character digit and letter symbols.

## Risks

Duplicate symbol strings produce multiple compile errors but continue generating output. Unsupported expression forms are rejected and require extending this macro. Environment symbol support is unavailable in the unit-test path, so tests expect that specific error.

## Test/build signals

The in-file `symbols::tests` module parses the real `rustc_span` invocation and verifies generated tokens parse as Rust items. Downstream `rustc_span` builds validate the generated constants and interner constructor.

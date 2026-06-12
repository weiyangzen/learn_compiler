# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/inert_attr_macro.rs

## Purpose

This file provides rust-analyzer's table of compiler-recognized inert attributes for name resolution. It mirrors rustc's builtin attribute list, but strips most rustc-only metadata down to the attribute name and accepted syntactic template. The table lets later attribute processing distinguish builtin inert attributes such as `cfg`, `derive`, `repr`, `doc`, rustc internal attributes, and test-only attributes from user-defined or active macro attributes.

## Important APIs/Data Structures

- `BuiltinAttribute` stores the public attribute `name` and its `AttributeTemplate`.
- `AttributeTemplate` records whether the attribute accepts word form, list form, and/or string name-value form.
- `find_builtin_attr_idx(name: &Symbol) -> Option<usize>` lazily builds a `OnceLock<FxHashMap<Symbol, usize>>` over `INERT_ATTRIBUTES` and returns the stable table index for a symbol.
- `INERT_ATTRIBUTES` is the authoritative slice of recognized builtin inert attributes in this crate.
- Local macros `template!`, `ungated!`, `gated!`, `rustc_attr!`, and `experimental!` preserve a rustc-like source shape while only constructing `BuiltinAttribute` values.

## Control Flow

The runtime path is deliberately small. `find_builtin_attr_idx` initializes the lookup table on first use by iterating `INERT_ATTRIBUTES`, interning each attribute name, and mapping it to its index. Later calls reuse the `OnceLock` value and perform a hash lookup. The rest of the file is static data construction: macro invocations expand to `BuiltinAttribute { name, template }` entries, while gates, duplicate policies, and diagnostic text are ignored except where they keep the source list close to rustc.

## Dependencies

The file depends on `intern::Symbol` for attribute-name interning, `rustc_hash::FxHashMap` for fast lookup, and `std::sync::OnceLock` for lazy global initialization. It does not call into parsing or expansion code directly; consumers use the exported table and lookup helper.

## Integration Points

This table is exported through `hir_expand::inert_attr_macro` and is used by name resolution and attribute lowering to recognize compiler-known attributes without treating them as procedural macros. The stable order matters because `find_builtin_attr_idx` returns table indexes, so additions and synchronization with rustc should be reviewed with consumers that persist or compare indexes.

## Risks

The major risk is drift from rustc. If rustc adds, removes, or changes builtin attributes and this table is not synchronized, rust-analyzer can misclassify attributes during name resolution. The template data is intentionally shallow, so consumers must not assume full rustc validation semantics. The macros also discard gate and duplicate policy information, which is fine for name resolution but risky if reused for diagnostics without adding that metadata back.

## Test/Build Signals

There are no local tests in this file. Useful signals are a successful `hir-expand` build, name-resolution tests involving builtin attributes, and any tests that check attribute macro discovery around `derive`, `cfg_attr`, `macro_use`, proc-macro marker attributes, and rustc internal attributes. Synchronization comments at the top identify the upstream rustc commit used as the comparison point.

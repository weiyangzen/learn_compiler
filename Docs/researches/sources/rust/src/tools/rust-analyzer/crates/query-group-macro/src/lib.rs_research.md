# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/src/lib.rs

## Purpose
This file implements the `#[query_group]` attribute macro. It parses an old-style Salsa query trait and rewrites it into a `#[salsa_macros::db]` trait, blanket implementation, generated input data struct, setters, and tracked helper function.

## Important APIs/Data Structures
`query_group` is the proc-macro entrypoint and delegates to `query_group_impl`. `SalsaAttr` captures `#[salsa::...]` attributes after filtering non-Salsa attributes. `QueryKind` classifies each trait method as input, tracked, tracked-with-Salsa-struct, or transparent. `Cycle` parses `cycle_fn`, `cycle_initial`, and `cycle_result` options. `Parenthesized<T>` is a helper parser for attributes like `#[salsa::invoke(path)]`. `SelfToDbRewriter` rewrites `self` paths in default method bodies to `db`, and `RemoveAttrsFromTraitMethods` strips query-specific attributes from the final public trait.

## Control Flow
The macro parses the input as `syn::ItemTrait`, appends `#[salsa_macros::db]`, derives names such as `<Trait>Data` and `create_data_<Trait>`, then iterates over trait methods. For each method it filters Salsa attributes, determines query kind, parses options, validates input methods and return types, optionally rewrites default bodies, and pushes an IR value from `queries.rs`. After collecting method implementations, it generates setter signatures for input queries, appends those signatures to the trait, emits a blanket implementation for all `DB: <supertraits>`, creates a Salsa input struct with optional fields, and emits a tracked data-constructor function.

## Dependencies
The implementation depends on `syn` for parsing and AST mutation, `quote` for code generation, `proc_macro`/`proc_macro2` for token streams, and the local `queries` module for token emission IR. The generated code depends on `salsa_macros` and `salsa` names being available to downstream crates.

## Integration Points
Generated traits and impls integrate with Salsa database traits through `#[salsa_macros::db]`, generated `#[salsa_macros::tracked]` shims, and generated `#[salsa_macros::input]` data structs. Supertraits are preserved and used as blanket-impl bounds, which lets traits layer on top of existing database traits.

## Risks
Attribute parsing is strict: unknown `#[salsa::...]` names and duplicate cycle options become compile errors. Input methods cannot accept parameters, and all queries must have return types. The `SelfToDbRewriter` only rewrites expression paths exactly named `self`, so unusual macro/default-body forms may not transform as intended. Generated identifier names may collide with user items such as `<Trait>Data` or `create_data_<Trait>`.

## Test/Build Signals
Integration tests cover arity, inputs, invoke forms, transparent queries, LRU options, result and tuple returns, multiple database traits, supertraits, and mixed old/new Salsa migration. Compile-time test success is the main signal because this file primarily generates Rust code.

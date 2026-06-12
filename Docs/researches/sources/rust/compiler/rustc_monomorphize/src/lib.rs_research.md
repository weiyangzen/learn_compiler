# Research: sources/rust/compiler/rustc_monomorphize/src/lib.rs

## Purpose
This is the crate root for `rustc_monomorphize`. It declares internal modules, implements a custom unsizing query helper, and registers this crate's query providers with rustc.

## Important APIs and Data Structures
The module declarations are `collector`, `errors`, `graph_checks`, `mono_checks`, `partitioning`, and `util`. The helper `custom_coerce_unsize_info` delegates to `rustc_hir_analysis::coherence::builtin::custom_coerce_unsize_info` using an inference context.

`provide` registers providers from `collector`, `partitioning`, and `mono_checks`, and sets `custom_coerce_unsize_info`.

## Control Flow
`custom_coerce_unsize_info` builds an inference context from `TyCtxt`, then calls the HIR analysis helper with source and target types. `provide` mutates the compiler `Providers` table in sequence, letting submodules install their query hooks.

## Dependencies
The file depends on `rustc_hir_analysis`, `rustc_middle::ty::{Ty, TyCtxt}`, `rustc_middle::util::Providers`, and `rustc_span::ErrorGuaranteed`. It also uses crate-level feature gates such as `let_chains`, `rustdoc_internals`, and `try_blocks`.

## Integration Points
`collector.rs` calls `crate::custom_coerce_unsize_info` to find the field involved in custom unsizing while collecting vtable methods. Provider registration is the main integration point with the rest of rustc; without it, mono item collection, partitioning, mono checks, and custom unsizing queries would not be available.

## Risks
Provider registration order must preserve expected overrides. The custom unsizing helper crosses crate boundaries into HIR analysis; changes in that API can break monomorphization. Feature gates at the crate root affect all submodules.

## Test and Build Signals
Bootstrap compilation is the primary build signal. Integration tests involving custom `CoerceUnsized`, mono item collection, and provider queries exercise this file indirectly.

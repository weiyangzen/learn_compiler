# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_impl.rs

## Purpose

This file implements assists for generating impl blocks: an inherent impl for an ADT, a trait impl placeholder for an ADT, and an impl of a selected trait for a placeholder type.

## Important APIs and Data Structures

- `generate_impl` creates `impl Type {}` after a struct/enum/union-like ADT.
- `generate_trait_impl` creates `impl TraitPlaceholder for Type {}` after an ADT.
- `generate_impl_trait` creates `impl Trait for TypePlaceholder { ... }` after a trait definition.
- `insert_impl` centralizes insertion after the nominal item with matching indentation.
- `extract_expr` finds the generated placeholder expression inside required trait methods for snippet placement.

## Control Flow

The ADT-based assists find an `ast::Adt`, reject positions inside a record field list, build the relevant impl with utility helpers, insert it after the ADT, and add snippet annotations inside the impl body or trait placeholder.

The trait-based assist finds an `ast::Trait`, asks HIR for trait items, filters associated items to include non-default required items while ignoring `doc(hidden)` items, builds an impl for a placeholder self type, and optionally populates required methods/types using `add_trait_assoc_items_to_impl`. Snippets target generic arguments, the self type placeholder, and either the generated `todo!()` expression or the impl body.

## Dependencies

This file uses syntax AST editing and local utilities from `crate::utils`: `generate_impl`, `generate_trait_impl_intransitive`, `filter_assoc_items`, and `add_trait_assoc_items_to_impl`. It uses HIR semantic conversion for trait definitions and associated item retrieval.

## Integration Points

The assists register as `generate_impl`, `generate_trait_impl`, and `generate_impl_trait`. They are core code-generation assists and reuse shared utility logic for preserving generics, where clauses, attributes, and trait required items.

## Risks

The ADT assists intentionally do not run inside record field lists to avoid noisy suggestions while editing fields. Snippet behavior depends on client snippet support. `generate_impl_trait` must correctly filter default and hidden associated items; changes in trait item filtering utilities can alter generated output. Placeholder trait/self types require user completion before the code builds.

## Test and Build Signals

Tests cover inherent and trait impl generation for simple, generic, lifetime, defaulted generic, const generic, attributed, and where-clause ADTs. Target range tests verify selection boundaries. Additional trait-impl tests cover required item generation and snippet placement.

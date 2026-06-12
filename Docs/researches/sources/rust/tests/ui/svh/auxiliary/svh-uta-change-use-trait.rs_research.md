# Research: sources/rust/tests/ui/svh/auxiliary/svh-uta-change-use-trait.rs

## Purpose
This Rust UI fixture covers strict version hash and cross-crate recompilation behavior. It is a UI compiletest test centered on `val`, `foo`, `TraitA`, `TraitB` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `val`, `foo`.
- Local types, traits, aliases, or unions: `TraitA`, `TraitB`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `traits::TraitA for ()`, `traits::TraitB for ()`.
- The important data boundary is the exported crate metadata/SVH contribution of public items, auxiliary crates, and use statements.

## Control Flow
Compiletest builds auxiliary crates in the annotated order, then compiles the primary crate to verify whether crate metadata hash changes do or do not force compatibility errors or recompilation-sensitive diagnostics.

## Dependencies
- Direct imports or extern crates: `traits::TraitB`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; crate metadata hashing and cross-crate dependency loading.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Cross-crate integration is central: the primary file often depends on ordered auxiliary crates to expose metadata hash changes.

## Risks
metadata hashing changes may intentionally alter compatibility or recompilation behavior, so the fixture must track public API significance precisely.

## Test/Build Signals
Compiletest directives: none; default UI compile behavior applies. Build signal: compiletest compares the compiler outcome and any associated baseline for this source.

# Research: sources/rust/tests/ui/svh/svh-use-trait.rs

## Purpose
This Rust UI fixture covers strict version hash and cross-crate recompilation behavior. It is a diagnostic test centered on `main` and expects diagnostics such as `found possibly newer version of crate `uta` which `utb` depends`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- The important data boundary is the exported crate metadata/SVH contribution of public items, auxiliary crates, and use statements.

## Control Flow
Compiletest builds auxiliary crates in the annotated order, then compiles the primary crate to verify whether crate metadata hash changes do or do not force compatibility errors or recompilation-sensitive diagnostics.

## Dependencies
- Direct imports or extern crates: `uta`, `utb`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; auxiliary crates: svh-uta-base.rs, svh-utb.rs, svh-uta-change-use-trait.rs; crate metadata hashing and cross-crate dependency loading.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `aux-build:svh-uta-base.rs`, `aux-build:svh-utb.rs`, `aux-build:svh-uta-change-use-trait.rs`, `normalize-stderr: "(crate `(\w+)`:) .*" -> "$1 $$PATH_$2"`. Auxiliary build integration depends on `svh-uta-base.rs`, `svh-utb.rs`, `svh-uta-change-use-trait.rs`. Diagnostic matching integrates with inline `//~` annotations for `found possibly newer version of crate `uta` which `utb` depends`. Cross-crate integration is central: the primary file often depends on ordered auxiliary crates to expose metadata hash changes.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; metadata hashing changes may intentionally alter compatibility or recompilation behavior, so the fixture must track public API significance precisely.

## Test/Build Signals
Compiletest directives: `aux-build:svh-uta-base.rs`, `aux-build:svh-utb.rs`, `aux-build:svh-uta-change-use-trait.rs`, `normalize-stderr: "(crate `(\w+)`:) .*" -> "$1 $$PATH_$2"`. Expected errors: 1 unique diagnostic tokens, including `found possibly newer version of crate `uta` which `utb` depends`.

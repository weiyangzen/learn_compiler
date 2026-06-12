# Research: sources/rust/src/tools/clippy/tests/ui/self_named_constructors.rs

## Purpose

This Clippy UI fixture exercises `self_named_constructors` behavior around constructors whose name repeats their return type. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `self_named_constructors`.
- Expected diagnostic markers target: `self_named_constructors`.
- Local data structures/types include `ShouldSpawn, ShouldNotSpawn, ShouldNotSpawnWithTrait, ShouldNotSpawnTrait, Item, Default, TraitSameTypeName, and SelfMethodShouldNotSpawn`.
- Functions and methods used as scenarios include `should_spawn, should_not_spawn, new, should_not_spawn_with_trait, self_method_should_not_spawn, and main`.
- Impl blocks exercise `ShouldSpawn, ShouldNotSpawn, ShouldNotSpawnTrait for ShouldNotSpawnWithTrait, ShouldNotSpawnWithTrait, TraitSameTypeName for ShouldNotSpawn, and SelfMethodShouldNotSpawn`.
- Harness attributes/directives include `#![warn(clippy::self_named_constructors)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `self_named_constructors`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `should_spawn, should_not_spawn, new, should_not_spawn_with_trait, self_method_should_not_spawn, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers trait or impl resolution so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `self_named_constructors` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 61 source lines; 1 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `self_named_constructors`.
- Expected-failure signal comes from 1 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.

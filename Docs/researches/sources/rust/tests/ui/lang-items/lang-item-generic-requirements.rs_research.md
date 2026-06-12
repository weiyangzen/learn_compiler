# Research: sources/rust/tests/ui/lang-items/lang-item-generic-requirements.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `lang-item-generic-requirements` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Checks that declaring a lang item with the wrong number of generic arguments errors rather than crashing (issue #83474, #83893, #87573, part of #9307, #79559)..

## Important APIs/Data Structures
- function `my_ptr_drop`
- function `start`
- function `ice`
- function `main`
- struct `MyPhantomData`
- struct `Foo`
- trait `MyPointeeSized`
- trait `MyMetaSized`
- trait `MySized`
- trait `MyAdd`
- trait `MyIndex`
- Feature gates: `lang_items`, `no_core`.
- Crate-level attributes/directives in code: `#![feature(lang_items, no_core)]`, `#![no_core]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include language item definition. Expected-failure annotations appear on 4 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `//~^^ ERROR: `add` lang item must be applied to a trait with 1 generic argument [E0718]` | `//~^ ERROR `drop_glue` lang item must be applied to a function with 1 generic` | `//~^^ ERROR: `index` lang item must be applied to a trait with 1 generic argument [E0718]` | `//~^ ERROR `phantom_data` lang item must be applied to a struct with 1 generic argument`.
- Source size: 70 lines, 1877 bytes; report generated from this file only.

# Research: sources/rust/tests/ui/lang-items/assoc-lang-items.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `assoc-lang-items` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: ! Check that associated items can be marked as lang items, so that they don't have to be looked up ! by name or by definition order indirectly..

## Important APIs/Data Structures
- function `foo`
- function `bar`
- function `test`
- function `main`
- struct `Bar`
- trait `Foo`
- type alias `MyType`
- impl `Bar`
- Feature gates: `lang_items`.
- Crate-level attributes/directives in code: `#![feature(lang_items)]`.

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
- Representative expected errors: `#[lang = "dummy_lang_item_1"] //~ ERROR definition` | `#[lang = "dummy_lang_item_2"] //~ ERROR definition` | `#[lang = "dummy_lang_item_3"] //~ ERROR definition` | `#[lang = "dummy_lang_item_4"] //~ ERROR definition`.
- Source size: 35 lines, 1373 bytes; report generated from this file only.

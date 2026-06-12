# Research: sources/rust/tests/ui/stability-attribute/allowed-through-unstable.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `allowed-through-unstable`. The leading source comment states: Test for new `#[rustc_allowed_through_unstable_modules]` attribute It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
No reusable API surface is defined; the file relies on top-level expressions, imports, attributes, or deliberately malformed code to exercise diagnostics. Important attributes/features: `rustc_allowed_through_unstable_modules`.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate allowed_through_unstable_core`, `use allowed_through_unstable_core::unstable_module::OldStableTraitAllowedThoughUnstable`, `use allowed_through_unstable_core::unstable_module::NewStableTraitNotAllowedThroughUnstable`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `WARN use of deprecated module \`allowed_through_unstable_core::unstable_module\`: use the new path ins`, `ERROR use of unstable library feature \`unstable_test_feature\``.

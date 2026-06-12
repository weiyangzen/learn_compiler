# Research: sources/rust/tests/ui/stability-attribute/stable-in-unstable.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stable-in-unstable`. The leading source comment states: This test is meant to test that we can have a stable item in an unstable module, and that calling that item through the unstable module is unstable, but that re-exporting it from another crate in a stable module is fine. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 impls, 7 mods, 4 structs. Key names: `mod isolated1`, `mod isolated2`, `struct LocalType`, `impl OldTrait for LocalType`, `mod isolated3`, `struct LocalType`, `impl OldTrait for LocalType`, `mod isolated4`, `struct LocalType`, `impl stable_in_unstable_core::new_unstable_module::OldTrait for LocalType`, `mod isolated5`, `struct LocalType`, `impl stable_in_unstable_std::old_stable_module::OldTrait for LocalType`, `mod isolated6`, and 1 more.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate stable_in_unstable_core`, `extern crate stable_in_unstable_std`, `use stable_in_unstable_core::new_unstable_module`, `use stable_in_unstable_core::new_unstable_module::OldTrait`, `use stable_in_unstable_std::old_stable_module::OldTrait`, `use stable_in_unstable_core::new_unstable_module::OldTrait`, `use stable_in_unstable_core::new_unstable_module::{OldTrait}`, `use stable_in_unstable_core::new_unstable_module::*`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 6 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 6 inline expected-diagnostic marker(s), including `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``.

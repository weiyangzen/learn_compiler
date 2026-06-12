# Research: sources/rust/tests/ui/macros/issue-2804.rs

## Purpose
This UI test covers `issue-2804` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `format`, `println`.
- Function contexts: `add_interface`, `add_interfaces`, `lookup`, `main`.
- Named items/types: `Json`, `object`.
- Attributes/directives include `allow(non_camel_case_types)`, `allow(dead_code)`, `derive(Clone, Debug)`.

## Control Flow
- Macro invocations such as `format`, `println` drive expansion and diagnostic generation.
- The function item(s) `add_interface`, `add_interfaces`, `lookup`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `std::collections::{BTreeMap, HashMap}`, `std::option`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.

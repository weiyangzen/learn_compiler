# Research: sources/rust/tests/ui/stability-attribute/check-stability-issue-138319.rs

## Purpose
This UI test captures stability attribute checking for `check-stability-issue-138319`. It is primarily an expected-diagnostic test with inline warning annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 3 structs. Key names: `function _foo`, `struct _Bar`, `function _foo2`, `struct _Bar2`, `function _foo3`, `struct _Bar3`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `_foo`, `_foo2`, `_foo3`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `WARNING use of deprecated struct \`_Bar\`: reason`.

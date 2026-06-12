# Research: sources/rust/tests/ui/lint/unused/issue-47390-unused-variable-in-struct-pattern.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `issue 47390 unused variable in struct pattern`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; structs `SoulHistory`, `LovelyAmbition`, `Tuple`, `match`, `with`; enums `Large`; lint attributes `warn(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `match` expressions, `if`/`else` branches.

## Dependencies
feature gates or feature-like attributes `box_patterns`, `feature`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. inline diagnostics: WARN=16.

## Source-Derived Notes
- Notable comments: NOTE: `var` comes after `unused_var` lexicographically yet the warning | for `var` will be emitted before the one for `unused_var`. We use an | `IndexMap` to ensure this is the case instead of a `BTreeMap`..
- Lint/topic tokens seen in source: `unused`, `ing`.
- Macro calls present: `println`.

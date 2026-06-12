# Research: sources/rust/tests/ui/lint/unused-features/unused-library-features.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused library features`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
lint attributes `deny(unused_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
The file is mostly declarative; compiler phases consume the items and attributes directly. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
feature gates or feature-like attributes `step_trait`, `is_sorted`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=2, WARN=1.

## Source-Derived Notes
- Notable comments: Unused library features | Enabled via cfg_attr, unused.
- Lint/topic tokens seen in source: `unused`, `unused_features`.

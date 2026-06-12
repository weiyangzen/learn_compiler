# Research: sources/rust/tests/ui/lint/rustdoc-renamed.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `rustdoc renamed`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
lint attributes `deny(unknown_lints)`, `deny(renamed_and_removed_lints)`, `deny(rustdoc::x)`, `deny(rustdoc::intra_doc_link_resolution_failure)`, `deny(intra_doc_link_resolution_failure)`, `deny(non_autolinks)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
The file is mostly declarative; compiler phases consume the items and attributes directly. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=1, NOTE=1.

## Source-Derived Notes
- Notable comments: both allowed, since the compiler doesn't yet know what rustdoc lints are valid | FIXME: the old names for rustdoc lints should warn by default once `rustdoc::` makes it to the | stable channel..
- Lint/topic tokens seen in source: `rustdoc`, `unknown_lints`, `renamed_and_removed_lints`, `ed`, `intra_doc_link_resolution_failure`, `non_autolinks`, `by`.

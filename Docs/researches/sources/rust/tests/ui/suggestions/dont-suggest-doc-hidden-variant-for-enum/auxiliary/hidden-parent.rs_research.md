# Research: sources/rust/tests/ui/suggestions/dont-suggest-doc-hidden-variant-for-enum/auxiliary/hidden-parent.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-doc-hidden-variant-for-enum/auxiliary/hidden-parent.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a auxiliary crate/module, UI compiletest case and keeps the compiler behavior around `hidden-parent.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Imported or linked items: `extern crate core`

## Control Flow

There is no runtime entry point; the important behavior is exercised while rustc parses, expands, type-checks, lays out, or reports diagnostics for the items.

## Dependencies

- Crate attributes: `#![crate_type = "lib"]`
- Source-level dependencies: `extern crate core`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The file is an auxiliary crate/module used by neighboring tests through `aux-build`, `extern crate`, or path/module inclusion.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: UI compiletest case.
- As an auxiliary source, success is measured through dependent UI tests rather than a standalone expectation file.

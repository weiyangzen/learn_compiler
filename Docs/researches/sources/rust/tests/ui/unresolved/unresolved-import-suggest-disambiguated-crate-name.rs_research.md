# Research: sources/rust/tests/ui/unresolved/unresolved-import-suggest-disambiguated-crate-name.rs

## Purpose

`sources/rust/tests/ui/unresolved/unresolved-import-suggest-disambiguated-crate-name.rs` is a rustc UI test focused on name resolution failure diagnostics and import recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `unresolved-import-suggest-disambiguated-crate-name.rs`. The file-level comments state the scenario as: Regression test for issue #116970. When we suggest importing an item from a crate found in the extern prelude and there happens to exist a module or type in the current scope with the same name as the crate, disambiguate the suggested path by making it global (i.e., by prefixing it with `::`). For context, when it can be avoided we don't prepend `::` to paths referencing crates from the extern prelude. See also `unresolved-import-avoid-suggesting-global-path.rs`.

## Important APIs/Data Structures

Important declared items are `mod library`, `mod module`. Imports and external crate hooks are `module::SomeUsefulType`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `mod library`, `mod module`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition: 2021`. Configuration directives: `compile-flags: --crate-type=lib`. Source-level dependencies include `module::SomeUsefulType`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unresolved/unresolved-import-suggest-disambiguated-crate-name.rs`. Compiletest reads the directives (`run-rustfix`, `compile-flags: --crate-type=lib`, `aux-crate:library=library.rs`, `edition: 2021`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for name resolution failure diagnostics and import recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `run-rustfix`, `compile-flags: --crate-type=lib`, `aux-crate:library=library.rs`, `edition: 2021`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unresolved/unresolved-import-suggest-disambiguated-crate-name.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

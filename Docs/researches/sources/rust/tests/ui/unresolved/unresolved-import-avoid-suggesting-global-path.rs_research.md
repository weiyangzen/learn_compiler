# Research: sources/rust/tests/ui/unresolved/unresolved-import-avoid-suggesting-global-path.rs

## Purpose

`sources/rust/tests/ui/unresolved/unresolved-import-avoid-suggesting-global-path.rs` is a rustc UI test focused on name resolution failure diagnostics and import recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `unresolved-import-avoid-suggesting-global-path.rs`. The file-level comments state the scenario as: Test that we don't prepend `::` to paths referencing crates from the extern prelude when it can be avoided[^1] since it's more idiomatic to do so. [^1]: Counterexample: `unresolved-import-suggest-disambiguated-crate-name.rs`

## Important APIs/Data Structures

Important declared items are `mod hygiene`, `mod library`, `mod module`, `mod glob`, `mod inner`, `mod library`, `mod module`, `fn main`. Imports and external crate hooks are `module::SomeUsefulType`, `inner::*`, `module::SomeUsefulType`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `mod hygiene`, `mod library`, `mod module`, `mod glob`, `mod inner`, `mod library`, plus 2 more. Inline `//~` annotations expect 2 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition: 2021`. Source-level dependencies include `module::SomeUsefulType`, `inner::*`, `module::SomeUsefulType`. Nightly feature gates appear in crate attributes: `decl_macro`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unresolved/unresolved-import-avoid-suggesting-global-path.rs`. Compiletest reads the directives (`aux-crate:library=library.rs`, `edition: 2021`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for name resolution failure diagnostics and import recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site.

## Test/Build Signals

Compiletest directives: `aux-crate:library=library.rs`, `edition: 2021`. Inline diagnostic markers: error=2. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unresolved/unresolved-import-avoid-suggesting-global-path.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

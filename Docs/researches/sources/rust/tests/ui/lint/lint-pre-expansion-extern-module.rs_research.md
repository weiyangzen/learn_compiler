# Research: sources/rust/tests/ui/lint/lint-pre-expansion-extern-module.rs

## Purpose
lint-pre-expansion-extern-module.rs is a check-pass UI test for Rust UI lint coverage. It exercises check_pass behavior, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: rust_2018_compatibility
- declared items: fn main, mod lint_pre_expansion_extern_module_aux

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main, mod lint_pre_expansion_extern_module_aux.
- The first diagnostic expectation is `//~? WARN \`try\` is a keyword in the 2018 edition`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ check-pass; //@ compile-flags: -W rust-2018-compatibility; //@ edition: 2015
- Compile flags/lint switches observed: rust-2018-compatibility
- Expected diagnostics: WARN=2

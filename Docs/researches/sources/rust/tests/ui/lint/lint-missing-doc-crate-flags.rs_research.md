# Research: sources/rust/tests/ui/lint/lint-missing-doc-crate-flags.rs

## Purpose
lint-missing-doc-crate-flags.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_docs, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_docs

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- The first diagnostic expectation is `//~ ERROR missing documentation for the crate`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -Dmissing-docs --crate-type=lib
- Compile flags/lint switches observed: missing-docs
- Expected diagnostics: ERROR=1

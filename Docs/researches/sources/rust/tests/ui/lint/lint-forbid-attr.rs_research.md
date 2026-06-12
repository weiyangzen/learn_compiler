# Research: sources/rust/tests/ui/lint/lint-forbid-attr.rs

## Purpose
lint-forbid-attr.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises deprecated using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated
- crate attributes: #![forbid(deprecated)] //~ NOTE `forbid` level set here
- item attributes: #[allow(deprecated)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `#![forbid(deprecated)] //~ NOTE \`forbid\` level set here`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- Expected diagnostics: NOTE=2, ERROR=1

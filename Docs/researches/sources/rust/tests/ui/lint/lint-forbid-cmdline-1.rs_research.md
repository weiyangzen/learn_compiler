# Research: sources/rust/tests/ui/lint/lint-forbid-cmdline-1.rs

## Purpose
lint-forbid-cmdline-1.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises deprecated, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: deprecated
- item attributes: #[allow(deprecated)] //~ ERROR allow(deprecated) incompatible with previous forbid [E0453]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `#[allow(deprecated)] //~ ERROR allow(deprecated) incompatible with previous forbid [E0453]`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes
- stability and deprecation diagnostics are sensitive to feature-gate state

## Test/Build Signals
- UI directives: //@ compile-flags: -F deprecated
- Compile flags/lint switches observed: deprecated
- Expected diagnostics: ERROR=1

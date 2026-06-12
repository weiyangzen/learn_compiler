# Research: sources/rust/tests/ui/lint/lint-removed-cmdline-deny.rs

## Purpose
lint-removed-cmdline-deny.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, warnings, renamed_and_removed_lints, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, warnings, renamed_and_removed_lints, raw_pointer_derive
- crate attributes: #![warn(unused)]
- item attributes: #[deny(warnings)]
- declared items: fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `fn main() { let unused = (); } //~ ERROR unused variable: \`unused\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags:-D renamed-and-removed-lints -D raw_pointer_derive; //@ dont-require-annotations: NOTE
- Compile flags/lint switches observed: renamed-and-removed-lints, raw_pointer_derive
- Expected diagnostics: ERROR=4, NOTE=2

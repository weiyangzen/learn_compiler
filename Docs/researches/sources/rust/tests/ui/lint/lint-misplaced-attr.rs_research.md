# Research: sources/rust/tests/ui/lint/lint-misplaced-attr.rs

## Purpose
lint-misplaced-attr.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, warnings, unused_attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_attributes
- crate attributes: #![deny(unused_attributes)], #![crate_type = "bin"] //~ ERROR the `#![crate_type]` attribute can only be used at the crate root
- item attributes: #[crate_type = "bin"] fn main() {} //~ ERROR should be an inner
- declared items: mod a

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include mod a.
- The first diagnostic expectation is `#![crate_type = "bin"] //~ ERROR the \`#![crate_type]\` attribute can only be used at the crate root`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2

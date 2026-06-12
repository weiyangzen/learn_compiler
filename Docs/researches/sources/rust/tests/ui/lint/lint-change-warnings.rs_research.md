# Research: sources/rust/tests/ui/lint/lint-change-warnings.rs

## Purpose
lint-change-warnings.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises warnings using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: warnings, dead_code
- crate attributes: #![deny(warnings)], #![allow(dead_code)]
- item attributes: #[allow(warnings)], #[warn(warnings)], #[forbid(warnings)]
- declared items: fn main, fn foo, fn bar, fn baz

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn main, fn foo, fn bar, fn baz.
- The first diagnostic expectation is `while true {} //~ ERROR: infinite`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2, WARNING=1

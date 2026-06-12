# Research: sources/rust/tests/ui/lint/lint-directives-on-use-items-issue-10534.rs

## Purpose
lint-directives-on-use-items-issue-10534.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_upper_case_globals, unused, unused_imports using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_imports, non_upper_case_globals, dead_code
- crate attributes: #![deny(unused_imports)], #![allow(non_upper_case_globals)]
- item attributes: #[allow(dead_code)], #[allow(unused_imports)], #[allow(unused_imports)], #[deny(unused_imports)]
- declared items: mod a, mod b, use crate, use crate, mod c, use crate, plus 2 more

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include mod a, mod b, use crate, use crate, mod c, use crate, plus 2 more.
- The first diagnostic expectation is `use crate::a::x; //~ ERROR: unused import`, anchoring the lint flow for this test.

## Dependencies
- imports: use crate::a::x; //~ ERROR: unused import, use crate::a::y; // no error here, use crate::a::x, use crate::a::y; //~ ERROR: unused import

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2

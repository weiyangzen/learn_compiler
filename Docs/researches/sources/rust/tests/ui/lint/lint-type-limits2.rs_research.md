# Research: sources/rust/tests/ui/lint/lint-type-limits2.rs

## Purpose
lint-type-limits2.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, overflowing_literals, type_limits, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, overflowing_literals, unused_comparisons
- crate attributes: #![allow(dead_code)], #![warn(overflowing_literals)]
- declared items: fn main, fn bar, fn baz

## Control Flow
- Source-level flow centers on looping/control-flow constructs.
- Key declarations encountered by the compiler include fn main, fn bar, fn baz.
- The first diagnostic expectation is `128 > bar() //~ ERROR comparison is useless due to type limits`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -D unused-comparisons
- Compile flags/lint switches observed: unused-comparisons
- Expected diagnostics: ERROR=1, WARN=1

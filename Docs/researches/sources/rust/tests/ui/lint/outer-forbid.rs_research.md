# Research: sources/rust/tests/ui/lint/outer-forbid.rs

## Purpose
outer-forbid.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises non_snake_case, nonstandard_style, unused, forbidden_lint_groups, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, non_snake_case, forbidden_lint_groups, unused_variables, nonstandard_style
- crate attributes: #![forbid(unused, non_snake_case)], #![forbid(forbidden_lint_groups)]
- item attributes: #[allow(unused_variables)], #[allow(unused)] //~ ERROR incompatible with previous, #[allow(nonstandard_style)] //~ ERROR incompatible with previous
- declared items: fn foo, fn bar, fn main

## Control Flow
- Source-level flow centers on macro expansion.
- Key declarations encountered by the compiler include fn foo, fn bar, fn main.
- The first diagnostic expectation is `//~^ ERROR incompatible with previous`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -Z deduplicate-diagnostics=yes
- Expected diagnostics: ERROR=3, WARNING=2

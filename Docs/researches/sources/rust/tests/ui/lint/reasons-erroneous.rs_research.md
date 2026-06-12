# Research: sources/rust/tests/ui/lint/reasons-erroneous.rs

## Purpose
reasons-erroneous.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_copy_implementations, unsafe_code, unknown_lints, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: absolute_paths_not_starting_with_crate, reason, anonymous_parameters, these, for, we, plus 10 more
- crate attributes: #![warn(absolute_paths_not_starting_with_crate, reason = 0)], #![warn(anonymous_parameters, reason = b"consider these, for we have condemned them")], #![warn(bare_trait_objects, reasons = "leaders to no sure land, guides their bearings lost")], #![warn(unsafe_code, blerp = "or in league with robbers have reversed the signposts")], #![warn(elided_lifetimes_in_paths, reason("disrespectful to ancestors", "irresponsible to heirs"))], #![warn(ellipsis_inclusive_range_patterns, reason = "born barren", reason = "a freak growth")], plus 2 more
- declared items: fn main

## Control Flow
- Source-level flow centers on looping/control-flow constructs, unsafe blocks or unsafe items.
- Key declarations encountered by the compiler include fn main.
- The first diagnostic expectation is `//~^ ERROR malformed lint attribute`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags: -Zdeduplicate-diagnostics=yes
- Expected diagnostics: ERROR=7, NOTE=8, WARN=1

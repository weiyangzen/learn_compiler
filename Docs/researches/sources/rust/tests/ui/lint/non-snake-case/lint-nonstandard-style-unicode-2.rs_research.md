# Research: sources/rust/tests/ui/lint/non-snake-case/lint-nonstandard-style-unicode-2.rs

## Purpose
lint-nonstandard-style-unicode-2.rs is a diagnostic-emitting UI test for non_snake_case lint coverage. It exercises non_snake_case, nonstandard_style using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, non_snake_case
- crate attributes: #![allow(dead_code)], #![forbid(non_snake_case)]
- referenced APIs/types: Some
- declared items: fn 编程, fn Ц, fn 分__隔, fn _______不_连_续_的_存_在_______, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include fn 编程, fn Ц, fn 分__隔, fn _______不_连_续_的_存_在_______, fn main.
- The first diagnostic expectation is `//~^ ERROR function \`Ц\` should have a snake case name`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2

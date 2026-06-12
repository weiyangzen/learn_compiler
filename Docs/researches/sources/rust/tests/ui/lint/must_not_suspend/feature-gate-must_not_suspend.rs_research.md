# Research: sources/rust/tests/ui/lint/must_not_suspend/feature-gate-must_not_suspend.rs

## Purpose
feature-gate-must_not_suspend.rs is a diagnostic-emitting UI test for must_not_suspend lint coverage. It exercises must_not_suspend using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[must_not_suspend = "You gotta use Umm's, ya know?"] //~ ERROR the `#[must_not_suspend]`
- declared items: struct Umm, fn main

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- Key declarations encountered by the compiler include struct Umm, fn main.
- The first diagnostic expectation is `#[must_not_suspend = "You gotta use Umm's, ya know?"] //~ ERROR the \`#[must_not_suspend]\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- UI directives: //@ edition:2018
- Expected diagnostics: ERROR=1

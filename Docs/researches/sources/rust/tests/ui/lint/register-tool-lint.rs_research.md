# Research: sources/rust/tests/ui/lint/register-tool-lint.rs

## Purpose
register-tool-lint.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: xyz::my_lint, abc::my_lint
- crate attributes: #![crate_type = "lib"], #![feature(register_tool)], #![register_tool(xyz)], #![warn(xyz::my_lint)] // this should not error, #![warn(abc::my_lint)]

## Control Flow
- Source-level flow centers on top-level item checking and lint-level propagation.
- The first diagnostic expectation is `//~^ ERROR unknown tool name \`abc\` found in scoped lint`, anchoring the lint flow for this test.

## Dependencies
- feature gates: register_tool

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Touches tool-lint registration/expectation paths rather than only built-in lint names.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=2, HELP=2

# Research: sources/rust/tests/ui/lint/rfc-2383-lint-reason/expect_unused_inside_impl_block.rs

## Purpose
expect_unused_inside_impl_block.rs is a check-pass UI test for lint expectation reason coverage. It exercises unused, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused
- crate attributes: #![warn(unused)]
- item attributes: #[expect(unused)], #[expect(unused)], #[expect(unused)]
- declared items: struct OneUnused, struct TwoUnused, impl OneUnused, fn unused, impl TwoUnused, fn unused1, plus 2 more

## Control Flow
- Source-level flow centers on impl placement and method resolution.
- Key declarations encountered by the compiler include struct OneUnused, struct TwoUnused, impl OneUnused, fn unused, impl TwoUnused, fn unused1, plus 2 more.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- main risk is drift between the encoded lint expectation and rustc diagnostic behavior

## Test/Build Signals
- UI directives: //@ check-pass; //@ incremental
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.

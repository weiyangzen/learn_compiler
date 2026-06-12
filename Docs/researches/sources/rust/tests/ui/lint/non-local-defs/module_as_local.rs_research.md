# Research: sources/rust/tests/ui/lint/non-local-defs/module_as_local.rs

## Purpose
module_as_local.rs is a check-pass UI test for non_local_definitions lint coverage. It exercises non_camel_case_types, check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: non_camel_case_types
- item attributes: #[allow(non_camel_case_types)], #[allow(non_camel_case_types)]
- declared items: trait JoinTo, fn simple_one, mod posts, struct table, impl JoinTo, fn simple_two, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, impl placement and method resolution.
- Key declarations encountered by the compiler include trait JoinTo, fn simple_one, mod posts, struct table, impl JoinTo, fn simple_two, plus 2 more.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- UI directives: //@ check-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.

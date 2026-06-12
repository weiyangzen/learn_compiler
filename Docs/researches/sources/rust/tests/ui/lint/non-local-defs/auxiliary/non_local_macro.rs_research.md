# Research: sources/rust/tests/ui/lint/non-local-defs/auxiliary/non_local_macro.rs

## Purpose
non_local_macro.rs is a check/pass-style UI test for non_local_definitions lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- item attributes: #[macro_export], #[macro_export], #[macro_export]
- referenced APIs/types: Result, macro_rules
- declared items: const _IMPL_DEBUG, impl, fn fmt, const _MACRO_EXPORT

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include const _IMPL_DEBUG, impl, fn fmt, const _MACRO_EXPORT.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.

## Risks
- macro expansion hygiene can change whether lints are attributed to call sites or definitions
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.

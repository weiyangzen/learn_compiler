# Research: sources/rust/tests/ui/lint/non-local-defs/local.rs

## Purpose
local.rs is a check-pass UI test for non_local_definitions lint coverage. It exercises check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: Result
- declared items: use std, trait GlobalTrait, fn main, struct InsideMain, impl InsideMain, fn foo, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include use std, trait GlobalTrait, fn main, struct InsideMain, impl InsideMain, fn foo, plus 2 more.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- imports: use std::fmt::Debug
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.

## Risks
- locality detection depends on DefId ownership, nested items, and macro origin tracking

## Test/Build Signals
- UI directives: //@ check-pass; //@ edition:2021
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.

# Research: sources/rust/tests/ui/lint/lint-const-item-mutation.rs

## Purpose
lint-const-item-mutation.rs is a check-pass UI test for Rust UI lint coverage. It exercises check_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- referenced APIs/types: drop, Vec
- declared items: struct MyStruct, impl MyStruct, fn use_mut, struct Mutable, impl Drop, fn drop, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, unsafe blocks or unsafe items, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct MyStruct, impl MyStruct, fn use_mut, struct Mutable, impl Drop, fn drop, plus 2 more.
- The first diagnostic expectation is `ARRAY[0] = 5; //~ WARN attempting to modify`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ check-pass
- Expected diagnostics: WARN=8

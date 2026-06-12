# Research: sources/rust/tests/ui/lint/lint-unsafe-code.rs

## Purpose
lint-unsafe-code.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, unsafe_code using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_unsafe, dead_code, unsafe_code
- crate attributes: #![allow(unused_unsafe)], #![allow(dead_code)], #![deny(unsafe_code)]
- item attributes: #[allow(unsafe_code)], #[no_mangle] fn allowed2() {}, #[export_name = "foo"] fn allowed3() {}, #[no_mangle] fn foo() {} //~ ERROR: declaration of a `no_mangle` function, #[no_mangle] static FOO: u32 = 5; //~ ERROR: declaration of a `no_mangle` static, #[export_name = "bar"] fn bar() {}, plus 6 more
- referenced APIs/types: macro_rules
- declared items: struct Bar, struct Bar2, struct Bar3, mod allowed_unsafe, fn allowed, fn also_allowed, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, looping/control-flow constructs, unsafe blocks or unsafe items, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct Bar, struct Bar2, struct Bar3, mod allowed_unsafe, fn allowed, fn also_allowed, plus 2 more.
- The first diagnostic expectation is `#[no_mangle] fn foo() {} //~ ERROR: declaration of a \`no_mangle\` function`, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- Expected diagnostics: ERROR=28

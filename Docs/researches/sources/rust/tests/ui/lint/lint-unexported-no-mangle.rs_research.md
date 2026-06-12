# Research: sources/rust/tests/ui/lint/lint-unexported-no-mangle.rs

## Purpose
lint-unexported-no-mangle.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: dead_code, private_no_mangle_fns, no_mangle_const_items, private_no_mangle_statics
- item attributes: #[no_mangle], #[allow(dead_code)], #[no_mangle], #[no_mangle], #[no_mangle], #[no_mangle], plus 2 more
- declared items: fn foo, const FOO, const PUB_FOO, fn bar, static BAR, static PRIVATE_BAR, plus 1 more

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include fn foo, const FOO, const PUB_FOO, fn bar, static BAR, static PRIVATE_BAR, plus 1 more.
- The first diagnostic expectation is `const FOO: u64 = 1; //~ ERROR const items should never be \`#[no_mangle]\``, anchoring the lint flow for this test.

## Dependencies
- self-contained crate with no explicit external dependency beyond the compiler and standard prelude

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ compile-flags:-F private_no_mangle_fns -F no_mangle_const_items -F private_no_mangle_statics
- Compile flags/lint switches observed: private_no_mangle_fns, no_mangle_const_items, private_no_mangle_statics
- Expected diagnostics: ERROR=2, WARN=6

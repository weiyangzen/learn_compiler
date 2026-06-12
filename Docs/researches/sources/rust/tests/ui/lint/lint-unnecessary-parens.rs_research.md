# Research: sources/rust/tests/ui/lint/lint-unnecessary-parens.rs

## Purpose
lint-unnecessary-parens.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, unused_parens using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused_parens, while_true
- crate attributes: #![feature(impl_trait_in_fn_trait_return)], #![deny(unused_parens)], #![allow(while_true)] // for rustfix
- item attributes: #[derive(Eq, PartialEq)]
- referenced APIs/types: macro_rules
- declared items: struct X, impl X, fn foo, fn foo, fn bar, fn around_return_type, plus 2 more

## Control Flow
- Source-level flow centers on macro expansion, match arm evaluation, looping/control-flow constructs, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include struct X, impl X, fn foo, fn foo, fn bar, fn around_return_type, plus 2 more.
- The first diagnostic expectation is `return (1); //~ ERROR unnecessary parentheses around \`return\` value`, anchoring the lint flow for this test.

## Dependencies
- feature gates: impl_trait_in_fn_trait_return
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- macro expansion hygiene can change whether lints are attributed to call sites or definitions

## Test/Build Signals
- UI directives: //@ run-rustfix
- Expected diagnostics: ERROR=44

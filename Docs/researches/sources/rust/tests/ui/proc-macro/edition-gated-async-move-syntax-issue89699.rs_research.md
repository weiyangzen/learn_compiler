# Research: sources/rust/tests/ui/proc-macro/edition-gated-async-move-syntax-issue89699.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; compiletest directives include `edition`; expected diagnostics exercise `fn foo() {} //ERROR `async move` blocks are only...`. The file has 10 line(s) and 395 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`
- item attributes: `edition_gated_async_move_syntax::foo`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.

## Dependencies
- Uses `edition_gated_async_move_syntax`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- Compiletest directives: `edition 2018 and up (`async move`) is used on edition 2015`.
- Expected diagnostics include: `fn foo() {} //ERROR `async move` blocks are only allowed in Rust 2018 or later`.

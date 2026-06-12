# Research: sources/rust/tests/rustdoc-ui/intra-doc/global-path.rs

## Purpose
This source is a intra-doc link resolution test focused on global path. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 3 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Item`.
Documented links or markdown references include `[::Unresolved]`, `[::std::unresolved]`.
Representative first code token: `pub struct Item;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Item`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `edition:2018`. No inline `//~` diagnostic expectations were found in the source. The file has 11 lines, giving a compact UI-test surface for golden-output review.

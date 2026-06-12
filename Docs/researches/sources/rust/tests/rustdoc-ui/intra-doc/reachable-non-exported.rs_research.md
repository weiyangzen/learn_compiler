# Research: sources/rust/tests/rustdoc-ui/intra-doc/reachable-non-exported.rs

## Purpose
This source is a intra-doc link resolution test focused on reachable non exported. The file contains 1 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `mod private`, `struct ReachableButNotExported`, `fn foo`.
Documented links or markdown references include `[core::str::FromStr]`.
Representative first code token: `mod private {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod private`, `struct ReachableButNotExported`, `fn foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. The file has 13 lines, giving a compact UI-test surface for golden-output review.

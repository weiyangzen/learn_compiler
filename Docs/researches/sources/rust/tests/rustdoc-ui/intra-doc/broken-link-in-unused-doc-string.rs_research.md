# Research: sources/rust/tests/rustdoc-ui/intra-doc/broken-link-in-unused-doc-string.rs

## Purpose
This source is a intra-doc link resolution test focused on broken link in unused doc string. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 3 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Documented links or markdown references include `[1]`, `[2]`, `[3]`.
Representative first code token: `pub use {std, core};`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `pub use {std, core};`, `pub use {};`, `pub extern crate alloc;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `edition: 2021`. No inline `//~` diagnostic expectations were found in the source. The file has 16 lines, giving a compact UI-test surface for golden-output review.

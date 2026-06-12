# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_unsafe.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `proc macro unsafe` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`unsafe_block\``
- `crate/item attributes include \`proc_macro\``
- `lint/config focus inferred as \`proc_macro_unsafe\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`

## Dependencies
- `extern crate proc_macro`
- `use proc_macro::{Delimiter, Group, Ident, TokenStream, TokenTree}`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`
- `Referenced from primary tests through \`aux-build\` or crate imports, so its API surface must stay compatible with those call sites.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_unsafe.rs`
- `extension: .rs`
- `line_count: 13`
- `byte_count: 444`
- `functions: unsafe_block`

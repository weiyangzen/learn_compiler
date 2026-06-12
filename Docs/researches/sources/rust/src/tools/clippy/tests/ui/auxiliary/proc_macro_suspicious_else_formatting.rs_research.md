# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_suspicious_else_formatting.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `proc macro suspicious else formatting` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`read_ident\`, \`derive_bad_span\``
- `crate/item attributes include \`proc_macro_derive(DeriveBadSpan)\``
- `macro invocations include \`panic\`, \`assert_eq\``
- `lint/config focus inferred as \`proc_macro_suspicious_else_formatting\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro`
- `use proc_macro::{Delimiter, Group, Ident, Span, TokenStream, TokenTree, token_stream}`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`
- `Referenced from primary tests through \`aux-build\` or crate imports, so its API surface must stay compatible with those call sites.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_suspicious_else_formatting.rs`
- `extension: .rs`
- `line_count: 69`
- `byte_count: 2829`
- `functions: read_ident, derive_bad_span`

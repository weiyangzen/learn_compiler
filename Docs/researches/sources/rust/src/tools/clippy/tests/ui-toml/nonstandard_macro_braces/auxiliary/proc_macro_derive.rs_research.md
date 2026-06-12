# Research: sources/rust/src/tools/clippy/tests/ui-toml/nonstandard_macro_braces/auxiliary/proc_macro_derive.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `nonstandard macro braces` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`derive\`, \`foo_bar\``
- `crate/item attributes include \`proc_macro_derive(DeriveSomething)\`, \`proc_macro\``
- `macro invocations include \`vec\`, \`eprintln\``
- `lint/config focus inferred as \`nonstandard_macro_braces\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`

## Dependencies
- `extern crate proc_macro`
- `use proc_macro::TokenStream`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/nonstandard_macro_braces/auxiliary/proc_macro_derive.rs`
- `extension: .rs`
- `line_count: 13`
- `byte_count: 317`
- `functions: derive, foo_bar`

# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macros.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `proc macros` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`make_error\`, \`expect_tt\`, \`punct_with_span\`, \`group_with_span\`, \`with_span\`, \`external\`, \`write_with_span\`, \`make_it_big\` and 14 more`
- `structs: \`LookaheadIter\`, \`MacWriter\`, \`MacroArm\`, \`Expander\``
- `impl blocks: \`LookaheadIter\`, \`MacWriter\`, \`MacroArm\`, \`Expander\``
- `consts/statics: \`ESCAPE_CHAR\``
- `crate/item attributes include \`feature(proc_macro_span)\`, \`allow(clippy::needless_ifs, dead_code)\`, \`proc_macro\`, \`proc_macro\`, \`proc_macro\`, \`proc_macro_attribute\`, \`derive(Default)\``
- `macro invocations include \`format\`, \`syn::parse_macro_input\`, \`syn::parse_quote_spanned\`, \`quote::quote\``
- `lint/config focus inferred as \`clippy::needless_ifs\`, \`proc_macros\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro`
- `use core::mem`
- `use proc_macro::Delimiter::{self, Brace, Parenthesis}`
- `use proc_macro::Spacing::{self, Alone, Joint}`
- `use proc_macro::token_stream::IntoIter`
- `use proc_macro::{Group, Ident, Literal, Punct, Span, TokenStream, TokenTree as TT}`
- `use syn::spanned::Spanned`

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
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macros.rs`
- `extension: .rs`
- `line_count: 489`
- `byte_count: 18227`
- `functions: make_error, expect_tt, punct_with_span, group_with_span, with_span, external, write_with_span, make_it_big`
- `structs: LookaheadIter, MacWriter, MacroArm, Expander`
- `impl blocks: LookaheadIter, MacWriter, MacroArm, Expander`
- `consts/statics: ESCAPE_CHAR`
- `first_comment: / Make a \`compile_error!\` pointing to the given span.`

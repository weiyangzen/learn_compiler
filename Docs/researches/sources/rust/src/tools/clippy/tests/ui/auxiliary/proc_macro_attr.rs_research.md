# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_attr.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `proc macro attr` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`dummy\`, \`fake_async_trait\`, \`rename_my_lifetimes\`, \`make_name\`, \`mut_receiver_of\`, \`fake_main\`, \`block_on\`, \`fake_desugar_await\` and 3 more`
- `crate/item attributes include \`feature(proc_macro_hygiene, proc_macro_quote, box_patterns)\`, \`allow(clippy::useless_conversion, clippy::uninlined_format_args)\`, \`proc_macro_attribute\`, \`proc_macro_attribute\`, \`crate_type = "lib"\`, \`proc_macro_attribute\`, \`proc_macro_attribute\`, \`proc_macro_attribute\``
- `macro invocations include \`parse_macro_input\`, \`quote_spanned\`, \`parse_quote\`, \`quote\`, \`format\`, \`syn::parse_quote_spanned\`, \`vec\``
- `lint/config focus inferred as \`clippy::useless_conversion\`, \`clippy::uninlined_format_args\`, \`clippy::let_and_return\`, \`proc_macro_attr\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro`
- `extern crate quote`
- `extern crate syn`
- `use proc_macro::TokenStream`
- `use quote::{quote, quote_spanned}`
- `use syn::spanned::Spanned`
- `use syn::token::Star`
- `use syn::{
    FnArg, ImplItem, ItemFn, ItemImpl, ItemStruct, ItemTrait, Lifetime, Pat, PatIdent, PatType, Signature, TraitItem,
    Type, Visibility, parse_macro_input, parse_quote,
}`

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
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_attr.rs`
- `extension: .rs`
- `line_count: 190`
- `byte_count: 6081`
- `functions: dummy, fake_async_trait, rename_my_lifetimes, make_name, mut_receiver_of, fake_main, block_on, fake_desugar_await`
- `first_comment: Should not trigger \`empty_line_after_outer_attr\``

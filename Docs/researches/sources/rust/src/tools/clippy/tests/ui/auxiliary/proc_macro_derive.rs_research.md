# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_derive.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `proc macro derive` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `functions: \`derive\`, \`derive_std\`, \`fmt\`, \`derive_foo\`, \`lint\`, \`derive_use_self\`, \`new\`, \`mini_macro\` and 15 more`
- `structs: \`A\`, \`A\`, \`A\`, \`ExtraLifetime\`, \`A\`, \`NonCanonicalClone\``
- `impl blocks: \`::std::fmt::Display for A\`, \`A\`, \`ExtraLifetime\`, \`A\`, \`Clone for NonCanonicalClone\`, \`Copy for NonCanonicalClone\``
- `crate/item attributes include \`feature(proc_macro_quote, proc_macro_span)\`, \`allow(clippy::field_reassign_with_default)\`, \`allow(clippy::eq_op)\`, \`allow(clippy::literal_string_with_formatting_args)\`, \`proc_macro_derive(DeriveSomething)\`, \`allow(dead_code)\`, \`proc_macro_derive(ImplStructWithStdDisplay)\`, \`proc_macro_derive(FieldReassignWithDefault)\``
- `macro invocations include \`assert_eq\`, \`quote\`, \`write\`, \`println\`, \`line\`, \`unimplemented\`, \`todo\``
- `lint/config focus inferred as \`clippy::field_reassign_with_default\`, \`clippy::eq_op\`, \`clippy::literal_string_with_formatting_args\`, \`clippy::missing_const_for_fn\`, \`proc_macro_derive\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro`
- `use proc_macro::{Delimiter, Group, Ident, Literal, Punct, Spacing, Span, TokenStream, TokenTree, quote}`
- `extern crate core`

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
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/proc_macro_derive.rs`
- `extension: .rs`
- `line_count: 243`
- `byte_count: 7808`
- `functions: derive, derive_std, fmt, derive_foo, lint, derive_use_self, new, mini_macro`
- `structs: A, A, A, ExtraLifetime, A, NonCanonicalClone`
- `impl blocks: ::std::fmt::Display for A, A, ExtraLifetime, A, Clone for NonCanonicalClone, Copy for NonCanonicalClone`
- `first_comment: Should not trigger \`used_underscore_binding\``

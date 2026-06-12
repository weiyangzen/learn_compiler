# Research: sources/rust/src/tools/clippy/tests/ui-toml/renamed_function_params/renamed_function_params.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `renamed function params` scenario. Harness directives such as `no-rustfix` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`from\`, \`to_string\`, \`from\`, \`eq\`, \`ne\`, \`foo\`, \`bar\`, \`baz\` and 14 more`
- `structs: \`A\`, \`B\``
- `enums: \`C\``
- `traits: \`MyTrait\`, \`CustomTraitA\`, \`CustomTraitB\``
- `impl blocks: \`From<A> for String\`, \`ToString for A\`, \`std::convert::From<B> for String\`, \`PartialEq for B\`, \`MyTrait for B\`, \`Hash for B\`, \`B\`, \`std::ops::Add<B> for C\` and 2 more`
- `macros: \`impl_trait\``
- `crate/item attributes include \`warn(clippy::renamed_function_params)\`, \`allow(clippy::partialeq_ne_impl, clippy::to_string_trait_impl)\`, \`allow(unused)\`, \`derive(Copy, Clone)\``
- `macro invocations include \`impl_trait\``
- `lint/config focus inferred as \`clippy::renamed_function_params\`, \`clippy::partialeq_ne_impl\`, \`clippy::to_string_trait_impl\`, \`renamed_function_params\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::hash::{Hash, Hasher}`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`no-rustfix\`, \`revisions\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/renamed_function_params/renamed_function_params.rs`
- `extension: .rs`
- `line_count: 113`
- `byte_count: 2382`
- `functions: from, to_string, from, eq, ne, foo, bar, baz`
- `structs: A, B`
- `enums: C`
- `traits: MyTrait, CustomTraitA, CustomTraitB`
- `impl blocks: From<A> for String, ToString for A, std::convert::From<B> for String, PartialEq for B, MyTrait for B, Hash for B, B, std::ops::Add<B> for C`
- `macros: impl_trait`
- `first_comment:`

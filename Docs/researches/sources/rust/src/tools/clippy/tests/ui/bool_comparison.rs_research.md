# Research: sources/rust/src/tools/clippy/tests/ui/bool_comparison.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `bool comparison` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`issue3703\`, \`eq\`, \`eq\`, \`partial_cmp\`, \`partial_cmp\`, \`func\`, \`issue3973\` and 6 more`
- `structs: \`Foo\``
- `impl blocks: \`PartialEq<bool> for Foo\`, \`PartialEq<Foo> for bool\`, \`PartialOrd<bool> for Foo\`, \`PartialOrd<Foo> for bool\``
- `macros: \`m\``
- `crate/item attributes include \`allow(non_local_definitions, clippy::needless_ifs)\`, \`warn(clippy::bool_comparison)\`, \`allow(clippy::non_canonical_partial_ord_impl)\`, \`allow(clippy::unnecessary_cast)\`, \`allow(clippy::nonminimal_bool)\``
- `macro invocations include \`m\``
- `lint/config focus inferred as \`clippy::needless_ifs\`, \`clippy::bool_comparison\`, \`clippy::non_canonical_partial_ord_impl\`, \`clippy::unnecessary_cast\`, \`clippy::nonminimal_bool\`, \`bool_comparison\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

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

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/bool_comparison.rs`
- `extension: .rs`
- `line_count: 152`
- `byte_count: 3890`
- `functions: main, issue3703, eq, eq, partial_cmp, partial_cmp, func, issue3973`
- `structs: Foo`
- `impl blocks: PartialEq<bool> for Foo, PartialEq<Foo> for bool, PartialOrd<bool> for Foo, PartialOrd<Foo> for bool`
- `macros: m`
- `first_comment: ok, don't lint on \`cfg\` invocation`

# Research: sources/rust/src/tools/clippy/tests/ui/bool_assert_comparison.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `bool assert comparison` scenario.

## Important APIs/Data Structures
- `functions: \`eq\`, \`not\`, \`eq\`, \`not\`, \`add\`, \`eq\`, \`not\`, \`main\` and 1 more`
- `structs: \`ImplNotTraitWithBool\`, \`NonCopy\``
- `enums: \`ImplNotTraitWithoutBool\``
- `impl blocks: \`PartialEq<bool> for ImplNotTraitWithoutBool\`, \`Not for ImplNotTraitWithoutBool\`, \`PartialEq<bool> for ImplNotTraitWithBool\`, \`Not for ImplNotTraitWithBool\`, \`Add for ImplNotTraitWithBool\`, \`PartialEq<bool> for NonCopy\`, \`Not for NonCopy\``
- `macros: \`a\`, \`b\`, \`in_macro\`, \`is_empty\``
- `crate/item attributes include \`allow(unused, clippy::assertions_on_constants, clippy::const_is_empty)\`, \`warn(clippy::bool_assert_comparison)\`, \`derive(Debug, Clone, Copy)\`, \`derive(Debug, Clone, Copy)\`, \`derive(Debug)\``
- `macro invocations include \`assert\`, \`assert_eq\`, \`a\`, \`b\`, \`assert_ne\`, \`debug_assert_eq\`, \`debug_assert_ne\`, \`renamed\`, \`println\`, \`in_macro\``
- `lint/config focus inferred as \`clippy::assertions_on_constants\`, \`clippy::const_is_empty\`, \`clippy::bool_assert_comparison\`, \`bool_assert_comparison\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::ops::{Add, Not}`
- `use debug_assert_eq as renamed`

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
- `path: sources/rust/src/tools/clippy/tests/ui/bool_assert_comparison.rs`
- `extension: .rs`
- `line_count: 231`
- `byte_count: 6310`
- `functions: eq, not, eq, not, add, eq, not, main`
- `structs: ImplNotTraitWithBool, NonCopy`
- `enums: ImplNotTraitWithoutBool`
- `impl blocks: PartialEq<bool> for ImplNotTraitWithoutBool, Not for ImplNotTraitWithoutBool, PartialEq<bool> for ImplNotTraitWithBool, Not for ImplNotTraitWithBool, Add for ImplNotTraitWithBool, PartialEq<bool> for NonCopy, Not for NonCopy`
- `macros: a, b, in_macro, is_empty`
- `first_comment: Implements the Not trait but with an output type`

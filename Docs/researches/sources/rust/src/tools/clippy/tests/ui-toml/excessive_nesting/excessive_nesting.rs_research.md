# Research: sources/rust/src/tools/clippy/tests/ui-toml/excessive_nesting/excessive_nesting.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `excessive nesting` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`a\`, \`b\`, \`c\`, \`lmao\`, \`bb\`, \`cc\`, \`l\`, \`a_but_not\` and 4 more`
- `structs: \`A\`, \`B\`, \`C\`, \`D\``
- `traits: \`Lol\``
- `impl blocks: \`A\`, \`B\`, \`C\``
- `macros: \`xx\``
- `consts/statics: \`X\``
- `crate/item attributes include \`rustfmt::skip\`, \`feature(custom_inner_attributes)\`, \`warn(clippy::excessive_nesting)\`, \`allow(
    unused,
    clippy::let_and_return,
    clippy::redundant_closure_cal\`, \`macro_use\`, \`allow(clippy::excessive_nesting)\``
- `macro invocations include \`println\`, \`external\`, \`with_span\`, \`xx\``
- `lint/config focus inferred as \`clippy::excessive_nesting\`, \`clippy::let_and_return\`, \`clippy::redundant_closure_call\`, \`clippy::no_effect\`, \`clippy::unnecessary_operation\`, \`clippy::never_loop\`, \`clippy::needless_ifs\`, \`clippy::collapsible_if\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macros`
- `use a::{b::{c::{d::{e::{f::{}}}}}}`
- `aux-build :../../ui/auxiliary/proc_macros.rs`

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
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/excessive_nesting/excessive_nesting.rs`
- `extension: .rs`
- `line_count: 238`
- `byte_count: 5210`
- `functions: a, b, c, lmao, bb, cc, l, a_but_not`
- `structs: A, B, C, D`
- `traits: Lol`
- `impl blocks: A, B, C`
- `macros: xx`
- `consts/statics: X`
- `first_comment: this is a mess, but that's intentional`

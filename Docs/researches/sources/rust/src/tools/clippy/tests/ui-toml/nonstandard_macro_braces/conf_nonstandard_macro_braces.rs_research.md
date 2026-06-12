# Research: sources/rust/src/tools/clippy/tests/ui-toml/nonstandard_macro_braces/conf_nonstandard_macro_braces.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `nonstandard macro braces` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`issue9913\`, \`issue15594\``
- `structs: \`S\``
- `macros: \`test\`, \`test2\`, \`type_pos\`, \`printlnfoo\``
- `crate/item attributes include \`warn(clippy::nonstandard_macro_braces)\`, \`allow(clippy::println_empty_string)\`, \`derive(proc_macro_derive::DeriveSomething)\`, \`rustfmt::skip\`, \`rustfmt::skip\`, \`rustfmt::skip\`, \`rustfmt::skip\`, \`expect(clippy::no_effect)\``
- `macro invocations include \`proc_macro_derive::foo_bar\`, \`vec\`, \`format_args\`, \`println\`, \`format\`, \`matches\`, \`quote\`, \`quote::quote\`, \`test\`, \`test2\``
- `lint/config focus inferred as \`clippy::nonstandard_macro_braces\`, \`clippy::println_empty_string\`, \`clippy::no_effect\`, \`nonstandard_macro_braces\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro_derive`
- `extern crate quote`
- `use quote::quote`
- `aux-build :proc_macro_derive.rs`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/nonstandard_macro_braces/conf_nonstandard_macro_braces.rs`
- `extension: .rs`
- `line_count: 91`
- `byte_count: 2012`
- `functions: main, issue9913, issue15594`
- `structs: S`
- `macros: test, test2, type_pos, printlnfoo`

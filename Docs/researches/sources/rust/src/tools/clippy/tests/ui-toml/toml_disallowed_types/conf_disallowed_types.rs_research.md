# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_disallowed_types/conf_disallowed_types.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `toml disallowed types` scenario.

## Important APIs/Data Structures
- `functions: \`bad_return_type\`, \`bad_arg_type\`, \`trait_obj\`, \`full_and_single_path_prim\`, \`const_generics\`, \`ip\`, \`listener\`, \`main\``
- `structs: \`HashMap\`, \`GenArg\``
- `consts/statics: \`BAD\`, \`FOO\``
- `crate/item attributes include \`warn(clippy::disallowed_types)\`, \`allow(clippy::diverging_sub_expression)\`, \`allow(clippy::disallowed_types)\``
- `macro invocations include \`todo\``
- `lint/config focus inferred as \`clippy::disallowed_types\`, \`clippy::diverging_sub_expression\`, \`toml_disallowed_types\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate quote`
- `extern crate syn`
- `use std::sync as foo`
- `use std::sync::atomic::AtomicU32`
- `use std::time::Instant as Sneaky`
- `use std::collections::HashMap`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_disallowed_types/conf_disallowed_types.rs`
- `extension: .rs`
- `line_count: 69`
- `byte_count: 1789`
- `functions: bad_return_type, bad_arg_type, trait_obj, full_and_single_path_prim, const_generics, ip, listener, main`
- `structs: HashMap, GenArg`
- `consts/statics: BAD, FOO`
- `first_comment: Regression test for https://github.com/rust-lang/rust-clippy/issues/12753`

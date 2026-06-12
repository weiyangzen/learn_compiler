# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_disallowed_methods/conf_disallowed_methods.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `toml disallowed methods` scenario.

## Important APIs/Data Structures
- `functions: \`local_fn\`, \`method\`, \`provided_method\`, \`implemented_method\`, \`implemented_method\`, \`f\`, \`main\`, \`test\` and 1 more`
- `structs: \`Struct\``
- `traits: \`Trait\``
- `impl blocks: \`Struct\`, \`Trait for Struct\``
- `crate/item attributes include \`allow(clippy::needless_raw_strings)\`, \`warn(clippy::disallowed_methods)\`, \`allow(clippy::useless_vec)\``
- `macro invocations include \`vec\``
- `lint/config focus inferred as \`clippy::needless_raw_strings\`, \`clippy::disallowed_methods\`, \`clippy::useless_vec\`, \`toml_disallowed_methods\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate futures`
- `extern crate regex`
- `use futures::stream::{empty, select_all}`
- `use regex::Regex`
- `use std::convert::identity`
- `use std::hint::black_box as renamed`
- `use std::pin::Pin`
- `use std::task::Context`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_disallowed_methods/conf_disallowed_methods.rs`
- `extension: .rs`
- `line_count: 98`
- `byte_count: 2240`
- `functions: local_fn, method, provided_method, implemented_method, implemented_method, f, main, test`
- `structs: Struct`
- `traits: Trait`
- `impl blocks: Struct, Trait for Struct`
- `first_comment: FIXME(f16_f128): add a clamp test once the function is available`

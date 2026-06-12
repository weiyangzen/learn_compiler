# Research: sources/rust/src/tools/clippy/tests/ui-toml/min_ident_chars/min_ident_chars.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `min ident chars` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`Owo\``
- `consts/statics: \`N\`, \`LONG\``
- `crate/item attributes include \`allow(nonstandard_style, unused)\`, \`warn(clippy::min_ident_chars)\``
- `lint/config focus inferred as \`clippy::min_ident_chars\`, \`min_ident_chars\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate extern_types`
- `use extern_types::{Aaa, LONGER, M, N as W}`
- `aux-build :extern_types.rs`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/min_ident_chars/min_ident_chars.rs`
- `extension: .rs`
- `line_count: 30`
- `byte_count: 581`
- `functions: main`
- `structs: Owo`
- `consts/statics: N, LONG`

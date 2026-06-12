# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_trivially_copy/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `toml trivially copy` scenario. Harness directives such as `no-rustfix` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`good\`, \`bad\`, \`main\``
- `structs: \`Foo\`, \`Bar\``
- `crate/item attributes include \`warn(clippy::trivially_copy_pass_by_ref)\`, \`allow(clippy::needless_pass_by_ref_mut)\`, \`derive(Copy, Clone)\`, \`derive(Copy, Clone)\``
- `lint/config focus inferred as \`clippy::trivially_copy_pass_by_ref\`, \`clippy::needless_pass_by_ref_mut\`, \`toml_trivially_copy\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`no-rustfix\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_trivially_copy/test.rs`
- `extension: .rs`
- `line_count: 23`
- `byte_count: 576`
- `functions: good, bad, main`
- `structs: Foo, Bar`

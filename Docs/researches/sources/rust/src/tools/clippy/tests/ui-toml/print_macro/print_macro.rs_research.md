# Research: sources/rust/src/tools/clippy/tests/ui-toml/print_macro/print_macro.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `print macro` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`foo\`, \`foo1\`, \`foo3\``
- `crate/item attributes include \`warn(clippy::print_stdout)\`, \`warn(clippy::print_stderr)\`, \`test\`, \`cfg(test)\``
- `macro invocations include \`print\`, \`eprint\``
- `lint/config focus inferred as \`clippy::print_stdout\`, \`clippy::print_stderr\`, \`print_macro\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`

## Dependencies
- `compile-flags : --test`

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
- `Compiletest directives must still be honored: \`compile-flags\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/print_macro/print_macro.rs`
- `extension: .rs`
- `line_count: 22`
- `byte_count: 331`
- `functions: foo, foo1, foo3`

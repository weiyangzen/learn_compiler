# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_inconsistent_struct_constructor/conf_inconsistent_struct_constructor.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `toml inconsistent struct constructor` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`check_body\`, \`cfg_all\`, \`cfg_any\``
- `structs: \`Foo\`, \`HirId\`, \`BodyVisitor\`, \`S\`, \`S\``
- `crate/item attributes include \`warn(clippy::inconsistent_struct_constructor)\`, \`allow(clippy::redundant_field_names)\`, \`allow(clippy::unnecessary_operation)\`, \`allow(clippy::no_effect)\`, \`derive(Default)\`, \`expect(clippy::bool_to_int_with_if)\`, \`allow(clippy::non_minimal_cfg)\`, \`cfg(all())\``
- `lint/config focus inferred as \`clippy::inconsistent_struct_constructor\`, \`clippy::redundant_field_names\`, \`clippy::unnecessary_operation\`, \`clippy::no_effect\`, \`clippy::bool_to_int_with_if\`, \`clippy::non_minimal_cfg\`, \`toml_inconsistent_struct_constructor\``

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

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_inconsistent_struct_constructor/conf_inconsistent_struct_constructor.rs`
- `extension: .rs`
- `line_count: 84`
- `byte_count: 1818`
- `functions: main, check_body, cfg_all, cfg_any`
- `structs: Foo, HirId, BodyVisitor, S, S`
- `first_comment: https://github.com/rust-lang/rust-clippy/pull/13737#discussion_r1859261645`

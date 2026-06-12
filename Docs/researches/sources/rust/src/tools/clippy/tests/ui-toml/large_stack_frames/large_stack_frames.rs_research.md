# Research: sources/rust/src/tools/clippy/tests/ui-toml/large_stack_frames/large_stack_frames.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `large stack frames` scenario.

## Important APIs/Data Structures
- `functions: \`create_array\`, \`f\`, \`f2\`, \`main\``
- `crate/item attributes include \`warn(clippy::large_stack_frames)\``
- `lint/config focus inferred as \`clippy::large_stack_frames\`, \`large_stack_frames\``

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

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/large_stack_frames/large_stack_frames.rs`
- `extension: .rs`
- `line_count: 17`
- `byte_count: 411`
- `functions: create_array, f, f2, main`
- `first_comment: We use this helper function instead of writing [0; 4294967297] directly to represent a`

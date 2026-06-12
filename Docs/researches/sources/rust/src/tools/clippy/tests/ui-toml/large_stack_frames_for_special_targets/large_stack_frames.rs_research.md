# Research: sources/rust/src/tools/clippy/tests/ui-toml/large_stack_frames_for_special_targets/large_stack_frames.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `large stack frames` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main_test\``
- `crate/item attributes include \`warn(clippy::large_stack_frames)\`, \`cfg(test)\`, \`expect(clippy::large_stack_frames)\`, \`test\``
- `lint/config focus inferred as \`clippy::large_stack_frames\`, \`large_stack_frames\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `compile-flags : --test`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`compile-flags\`, \`check-pass\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/large_stack_frames_for_special_targets/large_stack_frames.rs`
- `extension: .rs`
- `line_count: 13`
- `byte_count: 334`
- `functions: main_test`
- `first_comment: This test checks if \`clippy::large_stack_frames\` is working correctly when encountering functions`

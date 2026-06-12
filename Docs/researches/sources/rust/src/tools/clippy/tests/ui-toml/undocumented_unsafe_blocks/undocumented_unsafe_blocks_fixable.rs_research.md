# Research: sources/rust/src/tools/clippy/tests/ui-toml/undocumented_unsafe_blocks/undocumented_unsafe_blocks_fixable.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `undocumented unsafe blocks` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`unsafe_doc_comment\`, \`unsafe_block_doc_comment\`, \`main\``
- `crate/item attributes include \`warn(clippy::undocumented_unsafe_blocks, clippy::unnecessary_safety_comment)\``
- `lint/config focus inferred as \`clippy::undocumented_unsafe_blocks\`, \`clippy::unnecessary_safety_comment\`, \`undocumented_unsafe_blocks\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`

## Dependencies
- `aux-build :../../ui/auxiliary/proc_macro_unsafe.rs`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`aux-build\`, \`revisions\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/undocumented_unsafe_blocks/undocumented_unsafe_blocks_fixable.rs`
- `extension: .rs`
- `line_count: 20`
- `byte_count: 588`
- `functions: unsafe_doc_comment, unsafe_block_doc_comment, main`
- `first_comment: / SAFETY: Bla`

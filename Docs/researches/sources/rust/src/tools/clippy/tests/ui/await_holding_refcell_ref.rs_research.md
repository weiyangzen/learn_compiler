# Research: sources/rust/src/tools/clippy/tests/ui/await_holding_refcell_ref.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `await holding refcell ref` scenario.

## Important APIs/Data Structures
- `functions: \`bad\`, \`bad_mut\`, \`good\`, \`baz\`, \`also_bad\`, \`less_bad\`, \`not_good\`, \`block_bad\` and 1 more`
- `crate/item attributes include \`warn(clippy::await_holding_refcell_ref)\`, \`allow(clippy::manual_async_fn)\``
- `lint/config focus inferred as \`clippy::await_holding_refcell_ref\`, \`clippy::manual_async_fn\`, \`await_holding_refcell_ref\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`

## Dependencies
- `use std::cell::RefCell`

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
- `path: sources/rust/src/tools/clippy/tests/ui/await_holding_refcell_ref.rs`
- `extension: .rs`
- `line_count: 95`
- `byte_count: 1644`
- `functions: bad, bad_mut, good, baz, also_bad, less_bad, not_good, block_bad`

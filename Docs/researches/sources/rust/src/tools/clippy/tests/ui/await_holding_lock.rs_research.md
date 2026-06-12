# Research: sources/rust/src/tools/clippy/tests/ui/await_holding_lock.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `await holding lock` scenario.

## Important APIs/Data Structures
- `functions: \`bad\`, \`good\`, \`bad_rw\`, \`bad_rw_write\`, \`good_rw\`, \`also_bad\`, \`not_good\`, \`block_bad\` and 12 more`
- `crate/item attributes include \`warn(clippy::await_holding_lock)\`, \`allow(clippy::readonly_write_lock)\`, \`allow(clippy::manual_async_fn)\`, \`allow(clippy::manual_async_fn)\``
- `lint/config focus inferred as \`clippy::await_holding_lock\`, \`clippy::readonly_write_lock\`, \`clippy::manual_async_fn\`, \`await_holding_lock\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use super::baz`
- `use std::sync::{Mutex, RwLock}`
- `use super::baz`
- `use parking_lot::{Mutex, RwLock}`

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
- `path: sources/rust/src/tools/clippy/tests/ui/await_holding_lock.rs`
- `extension: .rs`
- `line_count: 206`
- `byte_count: 5402`
- `functions: bad, good, bad_rw, bad_rw_write, good_rw, also_bad, not_good, block_bad`
- `first_comment: When adding or modifying a test, please do the same for parking_lot::Mutex.`

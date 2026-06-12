# Research: sources/rust/src/tools/clippy/tests/ui/async_yields_async.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `async yields async` scenario.

## Important APIs/Data Structures
- `functions: \`poll\`, \`custom_future_type_ctor\`, \`f\`, \`main\`, \`check_expect_suppression\`, \`issue15552\`, \`bar\`, \`add\` and 1 more`
- `structs: \`CustomFutureType\`, \`CustomFutureType\``
- `impl blocks: \`Future for CustomFutureType\`, \`Add for CustomFutureType\`, \`Future for CustomFutureType\``
- `macros: \`call_bar\``
- `crate/item attributes include \`warn(clippy::async_yields_async)\`, \`allow(clippy::redundant_async_block)\`, \`rustfmt::skip\`, \`rustfmt::skip\`, \`allow(dead_code)\`, \`expect(clippy::async_yields_async)\`, \`allow(clippy::let_underscore_future)\``
- `macro invocations include \`println\`, \`call_bar\``
- `lint/config focus inferred as \`clippy::async_yields_async\`, \`clippy::redundant_async_block\`, \`clippy::let_underscore_future\`, \`async_yields_async\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use core::future::Future`
- `use core::pin::Pin`
- `use core::task::{Context, Poll}`
- `use std::future::{Future, Ready}`
- `use std::ops::Add`
- `use std::pin::Pin`
- `use std::task::{Context, Poll}`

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
- `path: sources/rust/src/tools/clippy/tests/ui/async_yields_async.rs`
- `extension: .rs`
- `line_count: 121`
- `byte_count: 2562`
- `functions: poll, custom_future_type_ctor, f, main, check_expect_suppression, issue15552, bar, add`
- `structs: CustomFutureType, CustomFutureType`
- `impl blocks: Future for CustomFutureType, Add for CustomFutureType, Future for CustomFutureType`
- `macros: call_bar`
- `first_comment: Don't warn for functions since you have to explicitly declare their`
